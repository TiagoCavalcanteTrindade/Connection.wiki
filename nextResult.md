The `nextResult` method of the class `Connection\MySQL` is the following:
```php
nextResult(\mysqli_result $result)
```
The `nextResult` method of the class `Connection\SQLite` is the following:
```php
nextResult(\SQLite3Result $result)
```
This function return the next row of a SQL query, this is also necessary if you query have 1 row.
## Samples
Select all rows of the database `database.sqlite3`:
```php
# require_once 'Connection/src/databases/SQLite.php';
$response = [];

$connection = new Connection\SQLite();

$result = $connection->select('test', '`text`');

while ($res = $connection->nextResult($result))
	$response[] = $res['text'];

$connection->close();

echo json_encode($response);
```
## Antipatterns
* Don't use `$res = $connection->nextResult($result)`.