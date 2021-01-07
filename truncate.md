The `truncate` method is the following:
```php
truncate(string $table) : void
```
It receives 1 param.  
**1<sup>st</sup> param** the `table` that you want to delete all rows.

## Samples
* ```php
  $connection->truncate('posts');
  ```