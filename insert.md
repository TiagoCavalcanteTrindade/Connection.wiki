The `insert` method insert a row into a table.  
It has:
* the following **required** cascading methods:
  * `what(array $what)`: receive the columns to insert the values into
  * `values(array $values)`: receive the values of the new row *(they'll be inserted into the respective column)*
* the `run` method, which insert the row

## Samples
* ```php
  $connection->table('sample')
  	->insert()
  	->what(['text'])
  	->values(['Hello, world'])
  	->run();
  ```