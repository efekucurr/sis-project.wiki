# CLI Usage

```bash
./sis add    --id 1001 --name Ali --surname Yilmaz --dept CSE --email ali@school.edu
./sis list
./sis update --id 1001 --email ali.yilmaz@school.edu
./sis delete --id 1001
./sis help
```

## Validation

| Field | Rule |
| --- | --- |
| id | positive whole number, at most 9 digits, unique |
| name, surname | letters, spaces, hyphens and apostrophes, at most 50 characters |
| dept | not empty, at most 100 characters |
| email | `name@domain.tld`, at most 100 characters, unique |

Errors are printed as `Error: <reason>` with exit code 1 and written to `/app/logs/sis.log`.
