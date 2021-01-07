* The `env file` is named `env.php`.
* all `envs` need to be defined with `putenv`, e.g.: `putenv('name=SQLite')`
* all `envs` are case sensitive
* all `env file` need to have the `env` *name*, its possible values are: `MySQL` (for MySQL and MariaDB), `PgSQL` and `SQLite`
* all `env file` need to have the `env` *database*, in *SQLite* it's the name of the database file, for other DBs it's the name of the database
* the specific `envs` for each DBs are:
  * `MySQL`/`MariaDB`: *host*, *port*, *user* and *password*
  * `PgSQL`: *host*, *port*, *user* and *password*

## Samples
* `MySQL`:
  ```php
  <?php
  	putenv('name=MysQL');
  	putenv('database=tests');
  	putenv('host=127.0.0.1');
  	putenv('port=3306');
  	putenv('user=root');
  	putenv('password=');
  ?>
  ```
* `MariaDB`:
  ```php
  <?php
  	putenv('name=MySQL');
  	putenv('database=tests');
  	putenv('host=127.0.0.1');
  	putenv('port=3306');
  	putenv('user=tiago');
  	putenv('password=');
  ?>
  ```
* `PgSQL`:
  ```php
  <?php
  	putenv('name=PgSQL');
  	putenv('database=tests');
  	putenv('host=127.0.0.1');
  	putenv('port=5432');
  	putenv('user=postgres');
  	putenv('password=');
  ?>
  ```
* `SQLite`:
  ```php
  <?php
  	putenv('name=SQLite');
  	putenv('database=database.sqlite3');
  ?>
  ```