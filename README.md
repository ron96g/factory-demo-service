# factory-demo-service

A tiny, dependency-free HTTP service used as a demo target for the software factory.

## Endpoints

- `GET /` → `{ "message": "hello from the factory demo service" }`

## Develop

```sh
node --test          # run the tests
node src/server.mjs  # start the service (PORT, default 3000)
```
