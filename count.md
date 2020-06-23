The `count` method of the classes `Connection\MySQL`, `Connection\PgSQL` and `Connection\SQLite` is the following:
```php
count(string $from, string $what = '*', string $where = null) : object
```
It receives 1 to 3 params.  
**1<sup>st</sup> param** the `table` that you're counting from.  
**2<sup>nd</sup> param** what you're counting.  
**3<sup>rd</sup> param** the `SQL filter` that you want to use (SQL WHERE).

### Sample
```php
$connection->count('posts');
```
## Antipatterns
* If you're using MySQL don't put the 2nd param, or put it with the value '*'.
* Don't name the result var with `$result`.
## Commom issues
* If you're using SQLite `count` always return 0. To solve this you need to count `*`.