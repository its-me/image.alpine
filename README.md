# Alpine container images

Alpine container images built on the [official `alpine` images](https://hub.docker.com/_/alpine), in two variants: `latest` (the newest stable release) and `edge` (rolling). Each variant comes as a base image plus Python, uv and ruff images on top of it, rebuilt daily.

## Images

Each variant produces the same four-tier image stack.

### Base

**Dockerfile:** [`Dockerfile`](Dockerfile)\
**Base:** `alpine:<variant>`

Minimal Alpine image, upgraded (`apk upgrade`) and with `ca-certificates` installed. Intended as a foundation for other images.

```
docker pull ghcr.io/its-me/alpine:latest
docker pull ghcr.io/its-me/alpine:edge
```

### Python

**Dockerfile:** [`Dockerfile.python`](Dockerfile.python)\
**Base:** the base image of the same variant

Adds `python3` and `py3-pip`.

```
docker pull ghcr.io/its-me/alpine:python
docker pull ghcr.io/its-me/alpine:edge-python
```

### uv

**Dockerfile:** [`Dockerfile.uv`](Dockerfile.uv)\
**Base:** the Python image of the same variant

Adds [uv](https://github.com/astral-sh/uv), installed from the official prebuilt musl release binary.

```
docker pull ghcr.io/its-me/alpine:uv
docker pull ghcr.io/its-me/alpine:edge-uv
```

### ruff

**Dockerfile:** [`Dockerfile.ruff`](Dockerfile.ruff)\
**Base:** the Python image of the same variant

Adds [ruff](https://github.com/astral-sh/ruff), installed from the official prebuilt musl release binary and verified against its published SHA-256 checksum.

```
docker pull ghcr.io/its-me/alpine:ruff
docker pull ghcr.io/its-me/alpine:edge-ruff
```

## Tags

`edge` tags are stamped with the upstream snapshot date embedded in Alpine's edge version (e.g. `20260805`), the same convention as the official `alpine` image.

| Tag | Description |
|-----|-------------|
| `latest` | `latest` base image |
| `YYMMDD` | Date-stamped `latest` base image |
| `<alpine version>` | `latest` base image, stamped with the Alpine version (e.g. `3.24.1`) |
| `python` | `latest` Python image |
| `python-YYMMDD` | Date-stamped `latest` Python image |
| `<alpine version>-python` | `latest` Python image, stamped with the Alpine version |
| `uv` | `latest` uv image |
| `uv-YYMMDD` | Date-stamped `latest` uv image |
| `uv-<uv version>` | `latest` uv image, stamped with the bundled uv release (e.g. `uv-0.11.32`) |
| `ruff` | `latest` ruff image |
| `ruff-YYMMDD` | Date-stamped `latest` ruff image |
| `ruff-<ruff version>` | `latest` ruff image, stamped with the bundled ruff release (e.g. `ruff-0.17.6`) |
| `edge` | `edge` base image |
| `edge-YYMMDD` | Date-stamped `edge` base image |
| `<snapshot date>` | `edge` base image, stamped with the snapshot date |
| `edge-python` | `edge` Python image |
| `edge-python-YYMMDD` | Date-stamped `edge` Python image |
| `<snapshot date>-edge-python` | `edge` Python image, stamped with the snapshot date |
| `edge-uv` | `edge` uv image |
| `edge-uv-YYMMDD` | Date-stamped `edge` uv image |
| `edge-uv-<uv version>` | `edge` uv image, stamped with the bundled uv release |
| `edge-ruff` | `edge` ruff image |
| `edge-ruff-YYMMDD` | Date-stamped `edge` ruff image |
| `edge-ruff-<ruff version>` | `edge` ruff image, stamped with the bundled ruff release |

## Platforms

Each variant builds whatever platforms Docker Hub currently publishes for `alpine:<variant>`, resolved from the upstream manifest at build time. The uv image excludes `linux/ppc64le` (uv publishes no build for it) and `linux/s390x` (uv only publishes a glibc build, unusable on musl). The ruff image excludes the same two plus `linux/riscv64`, for which ruff publishes no musl build.

## Registries

| Registry | Image |
|----------|-------|
| GitHub Container Registry | [`ghcr.io/its-me/alpine`](https://ghcr.io/its-me/alpine) |
| Docker Hub | [`1tsme/alpine`](https://hub.docker.com/r/1tsme/alpine) |
| Quay.io | [`quay.io/itsme/alpine`](https://quay.io/repository/itsme/alpine) |

## How it's built

- Each variant has its own workflow (`.github/workflows/{stable,edge}.yaml`), both built from the same four Dockerfiles; the variant and base tags are passed in as build-args (`VARIANT`, `BASE_TAG`, `PYTHON_TAG`)
- Every run rebuilds and republishes the variant's images: daily at 00:00 UTC and on manual dispatch, plus on pushes to `main` for `latest`
- The platform matrix is resolved from `alpine:<variant>`'s upstream manifest at run time, see [Platforms](#platforms)
- Each image carries an `org.opencontainers.image.version` label set to the Alpine version (visible via `docker inspect`)

## License

[MIT](LICENSE)
