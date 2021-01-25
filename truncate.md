The `truncate` method delete all rows from a table.  
It has:
* the run method, which delete the rows

## Samples
* ```php
  $connection->table('sample')
  	->truncate()
  	->run();
  ```