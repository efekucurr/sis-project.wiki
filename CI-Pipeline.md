# CI Pipeline

File: `.github/workflows/ci.yml`. Runs on every push and pull request to `main` and `develop`.

| Job | Steps |
| --- | --- |
| `shellcheck` | Lints `scripts/*.sh` and `sis` |
| `build-and-test` | Starts a PostgreSQL 17 service, installs libpqxx, creates the schema, builds with CMake and runs `ctest` |
| `docker-build` | Builds the application image |

All runners are pinned to `ubuntu-24.04` so CI uses the same libpqxx version as the application image. Base images are pulled from the public ECR mirror of the official Docker images (`public.ecr.aws/docker/library/...`), see [[Problems and Solutions]].
