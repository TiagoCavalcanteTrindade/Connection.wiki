The constructor of the class `Connection\SQLite` is the following:
```php
__construct(string $database = DATABASE)
```
It receives 0 to 1 param.  
**1<sup>st</sup> param** the `file` of the SQLite database.
## Antipatterns
* Put the params of the constructor in the constructor, the preferable is put in the file `.env.php` and require this file in the main file.
`.env.php` e.g. for `SQLite` class:
  ```php
  <?php
  	putenv('database=databases/database.sqlite3');
  ?>
  ```
* Don't use the extension `sqlite3` for the `SQLite` database file.
* Don't name the file of the `SQLite` database as `database.sqlite3`.
* Don't put the `SQLite` databases file in the folder `databases`.