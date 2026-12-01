# SafeAI SRE Take-Home Service

A small HTTP service written with the Go standard library. It has no database or external service dependency.

## Run

Requires Docker Compose. Go 1.22+ is needed only to run tests locally.

```sh
make up
```

The container listens on port 8080, published on localhost only, and restarts unless explicitly stopped. Docker Compose checks `/healthz` for health.

```sh
curl http://localhost:8080/healthz
curl http://localhost:8080/status
make down
```

`GET /healthz` returns `200` with the text `ok`. `GET /status` returns JSON describing the service and its status, for example:

```json
{"service":"safeai-sre-takehome","status":"ok"}
```

## Tests

```sh
make test
```
