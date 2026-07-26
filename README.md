# Website Clone

An initial Vite frontend with a Docker-based development environment.

## Development

Start the app with:

```sh
docker compose -f docker-compose.alloy.yaml up -d
```

The frontend runs at `http://localhost:5173` with live reload. Alloy exposes it through its preview at `http://localhost:8080`.

Build the production bundle inside the running container with:

```sh
docker compose -f docker-compose.alloy.yaml exec site npm run build
```
