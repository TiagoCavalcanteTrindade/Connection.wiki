The constructor of the class `Connection\MySQL` is the following:
```php
__construct(string $host = HOST, string $user = USER, string $password = PASSWORD, string $database = DATABASE, int $port = PORT)
```
It receives 0 to 4 params.  
**1<sup>st</sup> param** the `host` of the MySQL/MariaDB, usually is `localhost`.  
**2<sup>nd</sup> param** the `username` of the MySQL/MariaDB, usually is `root`.  
**3<sup>rd</sup> param** the `password` of the MySQL/MariaDB, usually is a empty string.  
**4<sup>th</sup> param** the `database's name` of the MySQL/MariaDB.
**5<sup>th</sup> param** the `port` of MySQL/MariaDB, usually is `3306`.
## Antipatterns
* Put the params of the constructor in the constructor, the preferable is put in the file `.env.php` and require this file in the main file.
  `.env.php` e.g. for `MySQL` class:
  ```php
  <?php
  	putenv('host=localhost');
  	putenv('user=root');
  	putenv('password=');
  	putenv('database=database');
  	putenv('port=3306');
  ?>
  ```