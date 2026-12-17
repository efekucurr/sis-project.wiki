# Docker Hub Image

Public image: https://hub.docker.com/r/fbu230304007/sis-project-app

| Tag | Platforms |
| --- | --- |
| `v1.0` | linux/amd64, linux/arm64 |
| `latest` | linux/amd64, linux/arm64 |

```bash
docker pull fbu230304007/sis-project-app:v1.0
```

The image is built and pushed with `./scripts/push.sh v1.0`, which uses `docker buildx` and QEMU emulation to build both architectures from an arm64 machine. Run `docker login -u fbu230304007` first.
