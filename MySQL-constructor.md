The constructor of the class `Connection\MySQL` is the following:
```php
__construct(string $host = HOST, string $user = USER, string $password = PASSWORD, string $database = DATABASE)
```
It receives 0 to 4 params.  
**1<sup>st</sup> param** the `host` of the MySQL, usually is `localhost`.  
**2<sup>nd</sup> param** the `username` of the MySQL, usually is `root`.  
**3<sup>rd</sup> param** the `password` of the MySQL, usually is a empty string.  
**4<sup>th</sup> param** the `database's name` of the MySQL.
## Antipatterns
* Put the params of the constructor in the constructor, the preferable is put in the file `.env.php` and require this file in the main file.
  `.env.php` e.g. for `MySQL` class:
  ```php
  <?php
  	putenv('host=localhost');
  	putenv('user=root');
  	putenv('password=');
  	putenv('database=database');
  ?>
  ```
  `.env.php` e.g. for `SQLite` class:
  ```php
  <?php
  	putenv('database=databases/database.sqlite3');
  ?>
  ```
* Don't name the file of the `SQLite` database as `database.sqlite3`.
* Don't use the extension `sqlite3` for the `SQLite` database file.
* Don't put the `SQLite` databases file in the folder `databases`.