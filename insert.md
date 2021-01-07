The `insert` method is the following:
```php
insert(string $table, array $what, array $values) : void
```
It receives 3 params.  
**1<sup>st</sup> param** the `table` that you're inserting in.  
**2<sup>nd</sup> param** the `row` that you're inserting in.  
**3<sup>rd</sup> param** the `values` that you're inserting.

## Samples
* ```php
  $connection->insert('posts', ['title', 'text'], ['foo', 'bar']);
  ```