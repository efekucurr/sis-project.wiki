# Testing

The tests use a small framework in `tests/test_framework.hpp` (TEST, CHECK, CHECK_THROWS) and are registered with CTest.

| Suite | Count | What it covers |
| --- | --- | --- |
| `unit_tests` | 11 | Validation of id, names, department and email |
| `integration_tests` | 11 | Add, find, list, update, delete against a real PostgreSQL, duplicate id and email, transaction rollback |

Integration tests use ids from 900000 upward and clean up after themselves.

## Running

```bash
./scripts/test.sh
```

The same tests run in GitHub Actions on every push and pull request (see [[CI Pipeline]]).
