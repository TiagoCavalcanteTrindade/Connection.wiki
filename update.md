The `update` method of the classes `Connection\MySQL`, `Connection\PgSQL` and `Connection\SQLite` is the following:
```php
update(string $from, string $what, string $where = null) : void
```
It receives 2 to 3 params.  
**1<sup>st</sup> param** the `table` that you're updating from.  
**2<sup>nd</sup> param** the `rows` that you're updating.  
**3<sup>rd</sup> param** the `SQL filter` that you want to use (SQL WHERE).

### Sample
```php
$connection->update('posts', 'title="bar"', 'text="foo"');
```