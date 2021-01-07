The `create` method is the following:
```php
create(string $table, array $columns) : void
```
It receives 2 params.  
**1<sup>st</sup> param** the `table's name` that you're creating.  
**2<sup>nd</sup> param** the `table's columns` that you're creating.

## Samples
* ```php
  $connection->create('posts', [
  	'title' => 'TEXT',
  	'text' => 'TEXT'
  ]);
  ```