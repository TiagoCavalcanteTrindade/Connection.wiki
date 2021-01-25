The `update` method change one or more rows in a table.  
It has:
* the following **required** cascading methods:
  * `what(array $what)`: receives what to change in the format `[check, 'OR'|'AND', check, ...]`, where check is `['='|'>'|'<'|'>='|'<='|'<>'|'LIKE', 'column_name', 'value']`
* the following **optional** cascading methods:
  * `where(array $where)`: receives where change in the format `[check, 'OR'|'AND', check, ...]`, where check is `['='|'>'|'<'|'>='|'<='|'<>'|'LIKE', 'column_name', 'value']`
* the `run` method, which change the rows

## Samples
* ```php
  $connection->table('sample')
  	->update()
  	->what([['=', 'text', 'Hello, you']])
  	->run();
  ```
* ```php
  $connection->table('sample')
  	->update()
  	->what([['=', 'name', 'Isabella']])
  	->where([['=', 'name', 'ISABELLA']])
  	->run();
  ```