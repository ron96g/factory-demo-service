# factory-demo-service

A tiny, dependency-free HTTP service used as a demo target for the software factory.

## Endpoints

### `GET /`

Returns `200 OK` with `content-type: application/json`:

```sh
curl -i http://localhost:3000/
```

```
HTTP/1.1 200 OK
content-type: application/json

{"message":"hello from the factory demo service"}
```

The route matches only the exact path `/`. Any other request returns `404` with `{"error":"not found"}`.

## Configuration

### `PORT`

The port the service listens on. Defaults to `3000`.

```sh
node src/server.mjs             # listens on 3000
PORT=8080 node src/server.mjs   # listens on 8080
```

On start the service logs `listening on <port>`.

## Develop

```sh
node --test          # run the tests
node src/server.mjs  # start the service
```
