To access all SQL methods you need to call the method `table` cascade the SQL method in its return.

The `table` method is the following:
```php
table(string $table)
```
It receives 1 parameter.  
**1<sup>st</sup> parameter**: the table where you are executing the SQL method.

## Samples
* ```php
  $rows = $connection->table('sample')
  	->select()
  	->what(['*'])
  	->run();
  ```