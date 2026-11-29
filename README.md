# springboot-otel-demo

```sh
podman compose up --build 
````

Swagger for the API: http://localhost:8080/swagger-ui.html
Swagger for the kafka listener: http://localhost:8081/swagger-ui.html
Jaeger: http://localhost:16686
Grafana: http://localhost:3000

![sketch](./sketch.png)

- a payment endpoint
- kafka topic
- b kafka listener
- b jdbc
- postgres
- otel jar + otel config 
- docker compose
- k8s?

## Chaos Monkey

Both services include Chaos Monkey for Spring Boot 4.0.0. Chaos is disabled by default and is activated explicitly with the `chaos-monkey` profile.

Start either service in chaos mode, for example:

```sh
cd a && SPRING_PROFILES_ACTIVE=chaos-monkey ./mvnw spring-boot:run
cd b && SPRING_PROFILES_ACTIVE=chaos-monkey ./mvnw spring-boot:run
```

With Docker Compose, add `SPRING_PROFILES_ACTIVE=chaos-monkey` to the environment of `a`, `b`, or both. Latency and exceptions remain disabled until enabled through the actuator:

```sh
curl -X POST http://localhost:8080/actuator/chaosmonkey/enable
curl -X POST http://localhost:8080/actuator/chaosmonkey/assaults \
  -H 'Content-Type: application/json' \
  -d '{"level":5,"deterministic":true,"latencyActive":true,"latencyRangeStart":500,"latencyRangeEnd":1500,"exceptionsActive":false,"killApplicationActive":false}'

curl -X POST http://localhost:8080/actuator/chaosmonkey/disable
```

Use port `8081` for service `b`. The chaos profile watches REST controllers in `a` and REST controllers, components, and repositories in `b`. Runtime configuration should only be exposed in controlled local or test environments.

## Toxiproxy for PostgreSQL

Docker Compose routes service `b`'s JDBC connection through Toxiproxy at `toxiproxy:5432`. PostgreSQL remains reachable only by the proxy on the Compose network for application traffic. Toxiproxy's control API is available on `http://localhost:8474`.

Reset all proxy state:

```sh
curl -X POST http://localhost:8474/reset
```

Simulate a 500 ms database latency:

```sh
curl -X POST http://localhost:8474/proxies/postgres/toxics \
  -H 'Content-Type: application/json' \
  -d '{"name":"postgres_latency","type":"latency","stream":"downstream","toxicity":1,"attributes":{"latency":500,"jitter":100}}'
```

Temporarily disable PostgreSQL traffic:

```sh
curl -X POST http://localhost:8474/proxies/postgres \
  -H 'Content-Type: application/json' \
  -d '{"enabled":false}'
```

Restore the proxy:

```sh
curl -X POST http://localhost:8474/proxies/postgres \
  -H 'Content-Type: application/json' \
  -d '{"enabled":true}'

curl -X POST http://localhost:8474/reset
```
