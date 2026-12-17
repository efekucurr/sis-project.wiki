# Problems and Solutions

| Problem | Cause | Solution |
| --- | --- | --- |
| Link error with `std::source_location` | libpqxx 7.8 on Ubuntu 24.04 was built for C++17, the project used C++20 | Set `CMAKE_CXX_STANDARD` to 17 |
| `free(): double free detected` when the program exits | libpqxx on Ubuntu 26.04 does not match our C++17 build | Base the app image on Ubuntu 24.04 and pin CI runners to `ubuntu-24.04` |
| `apt-get update`: Release file is not valid yet | The VM clock was days behind after a restart | Set the clock with `timedatectl set-time` |
| `ctest`: cannot create `/app/build/Testing` | The build folder belonged to root, the container runs as `appuser` | `chown -R appuser /app/logs /app/build` in the Dockerfile |
| CI: Docker pull failed, authentication required | Anonymous pulls from Docker Hub were refused on the GitHub runner | Pull `postgres:17` and `ubuntu:24.04` from `public.ecr.aws/docker/library` in CI; the Dockerfile takes `BASE_IMAGE` as a build argument |
| Image would not run on Intel/AMD machines | The VM is arm64 (Apple M3) | Multi-arch build with `docker buildx` (amd64 + arm64) |
| `git checkout` refused: local changes would be overwritten | Copied files were not committed yet | `git stash`, switch branch, `git stash pop` |
