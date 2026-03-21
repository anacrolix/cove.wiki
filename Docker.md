# Docker

Cove is available as a Docker image at https://hub.docker.com/r/anacrolix/cove.

Supported platforms: `linux/amd64`, `linux/arm64`, `linux/arm`.

Runs in headless mode with Ubuntu's ffmpeg packages pre-installed. IPv6 is disabled by default. Pass `-h` to see available flags.

The `dev` tag is whatever was most recently pushed — use at your own risk.

## Quick start

```
docker run --name cove \
  -p 8080:8080/tcp \
  -p 42069:42069/tcp \
  -p 42069:42069/udp \
  --mount source=cove,target=/data \
  anacrolix/cove
```

## Docker Compose

A `docker-compose.yml` is provided in the [public repo](https://github.com/anacrolix/cove/blob/main/docker-compose.yml).

```
docker compose up
```

## Ports

| Port | Protocol | Purpose |
|------|----------|---------|
| 8080 | TCP | Web interface — connect here to use cove |
| 42069 | TCP + UDP | BitTorrent and DHT incoming connections |

Port 42069 improves performance by allowing incoming connections but isn't required.

## Accessing the UI

Open http://localhost:8080 (or replace `localhost` with your Docker host's address). You may need to wait a few minutes the first time for search results to start appearing.

## Data

All persistent data is stored under `/data` in the container. The torrents DB in particular is worth preserving between runs — other data (transcode cache, torrent data, search index) can be regenerated.
