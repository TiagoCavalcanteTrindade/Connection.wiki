The `truncate` method of the classes `Connection\MySQL`, `Connection\PgSQL` and `Connection\SQLite` is the following:
```php
truncate(string $table) : void
```
It receives 1 param.  
**1<sup>st</sup> param** the `table` that you want to delete all rows.

### Sample
```php
$connection->truncate('posts');
```