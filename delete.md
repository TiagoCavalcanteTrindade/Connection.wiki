The `delete` method delete the rows from a table if a condition is true.  
It has:
* the following **required** cascading methods:
  * `where(array $where)`: receives the delete condition in the format `[check, 'OR'|'AND', check, ...]`, where check is `['='|'>'|'<'|'>='|'<='|'<>'|'LIKE', 'column_name', 'value']`
* the run method, which delete the rows

## Samples
* ```php
  $connection->table('sample')
  	->delete()
  	->where([['=', 'id',  1]])
  	->run();
  ```