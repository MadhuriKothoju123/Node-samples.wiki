``` java script
psql --version

where psql   # For Windows to get the location of postgres installation

psql -U postgres
ALTER USER postgres PASSWORD 'newpassword';

psql -U postgres -d employee_management -f src/migrations/001_create_tables.sql

```


* psql → The PostgreSQL command-line tool (PostgreSQL Shell).
* -U postgres → Specifies the user (postgres is the default superuser).
* -d employee_management → Specifies the database (employee_management).
* -f src/migrations/001_create_tables.sql → Executes the SQL file (001_create_tables.sql) located in src/migrations/