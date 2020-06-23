The constructor of the class `Connection\PgSQL` is the following:
```php
__construct(string $host = HOST, string $user = USER, string $password = PASSWORD, string $database = DATABASE, string $port = null)
```
It receives 0 to 5 params.  
**1<sup>st</sup> param** the `host` of the PgSQL, usually is `localhost`.  
**2<sup>nd</sup> param** the `username` of the PgSQL, usually is `root`.  
**3<sup>rd</sup> param** the `password` of the PgSQL, usually is a empty string.  
**4<sup>th</sup> param** the `database's name` of the PgSQL.  
**5<sup>st</sup> param** the `port` of the PgSQL, usually is `5432`.
## Antipatterns
* Put the params of the constructor in the constructor, the preferable is put in the file `.env.php` and require this file in the main file.
  `.env.php` e.g. for `PgSQL` class:
  ```php
  <?php
  	putenv('host=localhost');
  	putenv('user=root');
  	putenv('password=');
  	putenv('database=tests');
  	putenv('port=5432');
  ?>
  ```