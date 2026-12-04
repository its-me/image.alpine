<!-- Alpine images (latest/edge), with optional Python, uv and ruff layers. Updated daily. -->

# Alpine Container Images

Alpine container images built on the official images, published daily, across two variants: `latest` (the newest stable release) and `edge` (rolling).

## Images

Each variant produces the same four-tier image stack:

### Base

Minimal `alpine:<variant>` image, upgraded (`apk upgrade`) and with `ca-certificates` installed. Intended as a foundation for other images.

```
docker pull 1tsme/alpine:latest       # latest
docker pull 1tsme/alpine:edge
```

### Python

Extends the base image with `python3` and `py3-pip`. Built for the same platforms as the base image for that variant.

```
docker pull 1tsme/alpine:python       # latest
docker pull 1tsme/alpine:edge-python
```

### uv

Extends the Python image with [uv](https://github.com/astral-sh/uv), installed from the official prebuilt musl release binary — unlike glibc-based distros, uv publishes musl binaries for every platform this image builds, so no source compilation is needed anywhere.

```
docker pull 1tsme/alpine:uv           # latest
docker pull 1tsme/alpine:edge-uv
```

### ruff

Extends the Python image with [ruff](https://github.com/astral-sh/ruff), installed from the official prebuilt musl release binary and verified against its published SHA-256 checksum.

```
docker pull 1tsme/alpine:ruff      # latest
docker pull 1tsme/alpine:edge-ruff
```

## Platforms

Each variant builds whatever platforms Docker Hub currently publishes for `alpine:<variant>`, resolved from the upstream manifest at build time rather than hardcoded. The uv image additionally always excludes `linux/ppc64le` (uv publishes no build for it at all) and `linux/s390x` (uv only publishes a glibc build, unusable on musl-based Alpine). The ruff image excludes the same two plus `linux/riscv64`, for which ruff publishes no musl build.

## Tags

| Tag pattern | Description |
|-------------|-------------|
| `latest` | `latest` base image |
| `YYMMDD` | date-stamped `latest` base image |
| `<alpine version>` | `latest` base image, stamped with the underlying Alpine version (e.g. `3.24.1`) |
| `python` | `latest` Python image |
| `python-YYMMDD` | date-stamped `latest` Python image |
| `<alpine version>-python` | `latest` Python image, stamped with the underlying Alpine version |
| `uv` | `latest` uv image |
| `uv-YYMMDD` | date-stamped `latest` uv image |
| `uv-<uv version>` | `latest` uv image, stamped with the bundled uv release (e.g. `uv-0.11.32`) |
| `ruff` | `latest` ruff image |
| `ruff-YYMMDD` | date-stamped `latest` ruff image |
| `ruff-<ruff version>` | `latest` ruff image, stamped with the bundled ruff release (e.g. `ruff-0.17.6`) |
| `edge` | `edge` base image |
| `edge-YYMMDD` | date-stamped `edge` base image |
| `<snapshot date>` | `edge` base image, stamped with the upstream snapshot date embedded in Alpine's edge version (e.g. `20260805`), same as the official `alpine` image |
| `edge-python` | `edge` Python image |
| `edge-python-YYMMDD` | date-stamped `edge` Python image |
| `<snapshot date>-edge-python` | `edge` Python image, stamped with the upstream snapshot date |
| `edge-uv` | `edge` uv image |
| `edge-uv-YYMMDD` | date-stamped `edge` uv image |
| `edge-uv-<uv version>` | `edge` uv image, stamped with the bundled uv release |
| `edge-ruff` | `edge` ruff image |
| `edge-ruff-YYMMDD` | date-stamped `edge` ruff image |
| `edge-ruff-<ruff version>` | `edge` ruff image, stamped with the bundled ruff release |

Source: https://github.com/its-me/image.alpine
