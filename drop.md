The `drop` method drop a table.  
It has:
* the `run` method, which drop the table

## Samples
* ```php
  $connection->table('test')
  	->drop()
  	->run();
  ```