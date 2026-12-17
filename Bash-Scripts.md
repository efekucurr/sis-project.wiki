# Bash Scripts

All scripts use `set -Eeuo pipefail`, an `ERR` trap that prints the failing line, read settings from `.env`, and pass `shellcheck` without warnings.

| Script | What it does |
| --- | --- |
| `scripts/start.sh` | Creates `sis-net` and `sis-pgdata` if missing, starts or creates `sis-db`, waits with `pg_isready`, builds the app image and starts `sis-app` |
| `scripts/stop.sh` | Removes both containers and the network, keeps the volume |
| `scripts/status.sh` | Shows network, volume, containers and whether the database answers |
| `scripts/reset.sh` | Runs `stop.sh` and removes the volume (all data is deleted) |
| `scripts/test.sh` | Runs `ctest` inside `sis-app` |
| `scripts/push.sh [tag]` | Builds a multi-arch image (amd64, arm64) with `docker buildx` and pushes the tag and `latest` |
| `./sis ...` | Wrapper: `docker exec -i sis-app sis ...` |

## Idempotency

Running `start.sh` twice gives the same result: existing network, volume and database container are reused, not recreated. The app container holds no data, so it is recreated with the newest image.
