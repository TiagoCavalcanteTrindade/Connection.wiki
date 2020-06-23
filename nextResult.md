The `nextResult` method of the class `Connection\MySQL` is the following:
```php
nextResult(\mysqli_result $result)
```
The `nextResult` method of the class `Connection\SQLite` is the following:
```php
nextResult(\SQLite3Result $result)
```
This function return the next row of a SQL query, this is also necessary if you query have 1 row.  
It receives 1 param.  
**1<sup>st</sup> param** the `result` that you're selecting the next result.

**Warning**: the class `PgSQL` doesn't have a nextResult method, its equivalent is:
```php
foreach ($this->connection->select('test') as $res)
	$results[] = $res['text'];
```
## Samples
Select the `text` column of all rows of the table `test` in the database `database.sqlite3`:
```php
require_once '.env.php';
# require_once 'Connection/src/databases/SQLite.php';
$response = [];

$connection = new Connection\SQLite();

$result = $connection->select('test', '`text`');

while ($res = $connection->nextResult($result))
	$response[] = $res['text'];

$connection->close();

echo json_encode($response);
```
**Warning:** don't forget to add the const DATABASE in the file `.env.php`.
## Antipatterns
* Don't use `$res = $connection->nextResult($result)` if you're using `MySQL` or `SQLite`.
* If you're using `PgSQL` put the result of the select in a var (doesn't use the code bellow:
  ```php
  foreach ($this->connection->select('test') as $res)
	$results[] = $res['text'];
  ```
  )