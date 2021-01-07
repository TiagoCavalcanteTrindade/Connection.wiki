The `delete` method is the following:
```php
delete(string $table, array $where) : void
```
It receives 2 params.  
**1<sup>st</sup> param** the `table` that you're deleting from.  
**2<sup>nd</sup> param** the `SQL filter` that you want to use (SQL WHERE).

## Samples
* ```php
  $connection->delete('posts', [['=', 'title', 'Test']]);
  ```