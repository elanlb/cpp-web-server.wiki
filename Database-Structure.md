Because this is simply a proof of concept, I am using a generic employees table.

### Table `employees`
|employeeid|fullname|homeaddress|emailaddress|salary|
|----------|--------|-----------|------------|------|
|integer|varchar(256)|varchar(256)|varchar(256)|integer|

`psql=# CREATE TABLE employees (employeeid integer, fullname varchar(256), homeaddress varchar(256), emailaddress varchar(256), salary integer);`