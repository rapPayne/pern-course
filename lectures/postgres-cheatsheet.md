# psql Cheatsheet

| Task | Command |
|------|---------|
| Connect with a username | `psql -U <username>` |
| Exit | `\q` |
| List databases | `\l` |
| Connect to a database | `\c <database>` |
| List tables | `\dt` |
| Select all rows | `SELECT * FROM <table>;` |
| Select certain rows | `SELECT * FROM <table> WHERE <column> = <value>;` |
