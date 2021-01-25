The `select` method return zero or more rows from a table.  
It has:
* the following **required** cascading methods:
  * `what(array $what)`: receives an array of which columns return
* the following **optional** cascading methods:
  * `where(array $where)`: receives the condition to return the row in the format `[check, 'OR'|'AND', check, ...]`, where check is `['='|'>'|'<'|'>='|'<='|'<>'|'LIKE', 'column_name', 'value']`
  * `limit(int $limit)`: limit the number of rows to reutrn
  * `offset(int $offset)`: receives the number of first rows to don't return
* the `run` method, which return the rows

## Samples
* ```php
  $rows = $connection->table('sample')
  	->select()
  	->what(['*'])
  	->run();
  
  foreach ($rows as $row) {
  	echo $row['name'] . ':' . $row['email'];
  }
  ```
* ```php
  $connection->table('sample')
  	->select()
  	->what(['name', 'email'])
  	->limit(5)
  	->offset(15)
  	->run();
  ```