# Local Qdrant

This directory contains a minimal Docker Compose setup for running Qdrant locally.

## Requirements

- Docker Desktop or Docker Engine
- Docker Compose v2

## Start Qdrant

```sh
docker compose up -d
```

Qdrant stores data in `./qdrant_storage`, so collections survive container restarts.

## Browse Qdrant

- Web UI: http://localhost:6333/dashboard
- REST API: http://localhost:6333
- gRPC API: `localhost:6334`

## Check Status

```sh
docker compose ps
docker compose logs -f qdrant
```

You can also check the REST API directly:

```sh
curl http://localhost:6333
```

## Stop Qdrant

```sh
docker compose down
```

To stop Qdrant and delete local data:

```sh
docker compose down
rm -rf qdrant_storage
```

## Notes

This setup is intended for local development only. By default, Qdrant runs without authentication or encryption, so do not expose these ports to an untrusted network.
