<!-- Alpine container images (latest, edge) with Python, uv and ruff variants, rebuilt daily -->

# Alpine container images

Alpine container images built on the [official `alpine` images](https://hub.docker.com/_/alpine), in two variants: `latest` (the newest stable release) and `edge` (rolling). Each variant comes as a base image plus Python, uv and ruff images on top of it, rebuilt daily.

Source: [github.com/its-me/image.alpine](https://github.com/its-me/image.alpine)

## Images

Each variant produces the same four-tier image stack.

### Base

**Base:** `alpine:<variant>`

Minimal Alpine image, upgraded (`apk upgrade`) and with `ca-certificates` installed. Intended as a foundation for other images.

```
docker pull 1tsme/alpine:latest
docker pull 1tsme/alpine:edge
```

### Python

**Base:** the base image of the same variant

Adds `python3` and `py3-pip`.

```
docker pull 1tsme/alpine:python
docker pull 1tsme/alpine:edge-python
```

### uv

**Base:** the Python image of the same variant

Adds [uv](https://github.com/astral-sh/uv), installed from the official prebuilt musl release binary.

```
docker pull 1tsme/alpine:uv
docker pull 1tsme/alpine:edge-uv
```

### ruff

**Base:** the Python image of the same variant

Adds [ruff](https://github.com/astral-sh/ruff), installed from the official prebuilt musl release binary and verified against its published SHA-256 checksum.

```
docker pull 1tsme/alpine:ruff
docker pull 1tsme/alpine:edge-ruff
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

## License

[MIT](https://github.com/its-me/image.alpine/blob/main/LICENSE)
