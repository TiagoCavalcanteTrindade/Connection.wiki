The `select` method of the classes `Connection\MySQL`, `Connection\PgSQL` and `Connection\SQLite` is the following:
```php
select(string $from, string $what = '*', string $where = null) : object
```
It receives 1 to 3 params.  
**1<sup>st</sup> param** the `table` that you're selecting from.  
**2<sup>nd</sup> param** the `rows` that you're selecting.  
**3<sup>rd</sup> param** the `SQL filter` that you want to use (SQL WHERE).
### Sample
```php
$connection->select('posts', 'title');
```
See other samples [here](https://github.com/TiagoCavalcanteTrindade/Connection/wiki/nextResult#Samples)
## Antipatterns
* Don't put the 2<sup>nd</sup> param, or put it with the value `'*'`.
* Don't name the result var with `$result`.