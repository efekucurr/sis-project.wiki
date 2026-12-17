# Database Schema

The schema is in `db/init.sql`. PostgreSQL runs it automatically the first time the volume is empty.

| Column | Type | Rules |
| --- | --- | --- |
| `student_id` | INTEGER | primary key |
| `first_name` | VARCHAR(50) | not null |
| `last_name` | VARCHAR(50) | not null |
| `department` | VARCHAR(100) | not null |
| `email` | VARCHAR(100) | not null, unique |

## Transactions

Every operation in `StudentRepository` opens a `pqxx::work` transaction and calls `commit()` only when everything succeeded. If an exception is thrown, the transaction object is destroyed without commit and PostgreSQL rolls it back. The tests `uncommitted_transaction_is_rolled_back` and `failed_add_leaves_no_partial_data` check this.

## Persistence

The data is stored in the named volume `sis-pgdata`. `stop.sh` removes the containers but keeps the volume, so the data survives. Only `reset.sh` deletes the volume.
