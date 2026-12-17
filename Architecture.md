# Architecture

```
 sis-app (C++ / libpqxx)  --- private network "sis-net" --->  sis-db (postgres:17)
                                                                  |
                                                         named volume "sis-pgdata"
```

| Component | Description |
| --- | --- |
| `sis-db` | Official `postgres:17` image. Data lives in the named volume `sis-pgdata`. `db/init.sql` creates the schema on the first start. |
| `sis-app` | Our image `fbu230304007/sis-project-app`, built from the `Dockerfile` (Ubuntu 24.04, g++, CMake, libpqxx). The container stays running and the CLI is called with `docker exec`. |
| `sis-net` | Private Docker bridge network. The app reaches the database by its container name `sis-db`. The database port is not published to the host. |
| `.env` | Database user, password and name. Read by the scripts and passed to both containers. Not committed to Git. |

## Code layout

| File | Responsibility |
| --- | --- |
| `src/main.cpp` | Parses the command and options, prints results and errors |
| `src/validation.cpp` | Checks id, name, surname, department and email |
| `src/student_repository.cpp` | SQL for add, list, find, update and delete; every call runs in a `pqxx::work` transaction |
| `src/db.cpp` | Builds the connection string from environment variables |
| `src/logger.cpp` | Writes INFO and ERROR lines to the log file |

No Docker Compose is used; everything is orchestrated by the scripts in `scripts/`.
