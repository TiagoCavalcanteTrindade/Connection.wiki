The `count` method count one or more columns if they aren't null.  
It has:
* the following **required** cascading methods:
  * `what(array $what)`: set what count *(to count all rows pass `['*']` to this method)*
* the following **optional** cascading methods:
  * `where(array $where)`: receives a condition in the format `[check, 'OR'|'AND', check, ...]`, where check is `['='|'>'|'<'|'>='|'<='|'<>'|'LIKE', 'column_name', 'value']`
* the `run` method, which return the counted rows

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