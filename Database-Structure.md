### Table `users`
|username|name|email|hash|salt|session|
|--------|----|-----|----|----|-------|
|varchar(64)|varchar(64)|varchar(256)|varchar(256)|varchar(16)|varchar(64)|

`psql=# CREATE TABLE users (username varchar(64), name varchar(64), email varchar(64), hash varchar(256), salt varchar(16), session varchar(64));`