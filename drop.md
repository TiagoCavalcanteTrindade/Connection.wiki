The `drop` method of the classes `Connection\MySQL`, `Connection\PgSQL` and `Connection\SQLite` is the following:
```php
drop(string $table) : void
```
It receives 1 param.  
**1<sup>st</sup> param** the `table` that you want to delete.

### Sample
```php
$connection->drop('posts');
```