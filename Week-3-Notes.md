# Week 3 Notes (9 - 18 Dec): C++ Application, Testing, Documentation and Submission

## Planned (from the project brief)

- libpqxx connection, CRUD, error handling, logging, input validation
- Unit tests and GitHub Actions CI
- Final documentation, `reset.sh` and `push.sh`, final Docker Hub image
- Release tag and Blackboard submission by 18 Dec

## Done

- Initial README, `.env.example`, `db/init.sql` (#1, #2)
- `start.sh`, `stop.sh`, `status.sh` with `set -euo pipefail`, traps and `pg_isready`; checked that `start.sh` can run twice and that data survives (#3)
- Dockerfile and CRUD commands with validation, logging and transactions (#4, #5, #6)
- 22 unit and integration tests (#7)
- App container in `start.sh`, plus `reset.sh`, `push.sh`, `test.sh` and the `./sis` wrapper (#14)
- GitHub Actions CI: shellcheck, build and tests, docker build (#8)
- README, INSTALL and MANUAL (#17)
- Multi-arch image `v1.0` and `latest` on Docker Hub (#19)

## Problems

See [[Problems and Solutions]]: libpqxx version mismatch, VM clock, file permissions in the container, Docker Hub pulls in CI.

## Lessons

Starting late made week 3 very full. Splitting the work into small issues and pull requests kept it manageable.

## Next

- Release v1.0 (`develop` to `main`), submission, presentation and demo
