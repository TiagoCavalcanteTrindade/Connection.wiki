The `count` method count one or more columns if they aren't null.  
It has:
* the following required cascading methods:
  * `what(array $what)`: set what count *(to count all rows pass `['*']` to this method)*
  * `run() : int`: return the counted rows
* the following optional cascading methods:
  * `where(array $where)`: receives a `if` in the format `[check, 'OR'|'AND', check, ...]`, where check is `['='|'>'|'<'|'>='|'<='|'<>'|'LIKE', 'column_name', 'value']`

## Samples
* ```php
  $connection->table('sample')
  	->count()
  	->what(['*'])
  	->run();
  ```
* ```php
  $connection->table('sample')
  	->count()
  	->what(['name'])
  	->where([
  		['LIKE', 'name', 'Sophia'],
  		'OR',
  		['LIKE', 'name', 'Jacob']]
  	)->run();
  ```