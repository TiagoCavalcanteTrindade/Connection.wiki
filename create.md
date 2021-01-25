The `create` method create a table.  
It has:
* the following **required** cascading methods:
  * `columns(array $columns)`: receives the columns of the new table in the format `['column_name' => 'column_type', ...]`
* the `run` method, which create the table

## Samples
* ```php
  connection->table('sample')
  	->create()
  	->columns([
  		'id' => 'INT PRIMARY', 
  		'text' => 'TEXT'
  	])->run();
  ```