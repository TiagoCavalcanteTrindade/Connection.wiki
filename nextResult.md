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

## PgSQL equivalent
The class `PgSQL` doesn't have a nextResult method, its equivalent is:
```php
foreach ($this->connection->select('test') as $res)
	$results[] = $res['text'];
```
## Samples
Select the `text` column of all rows of the table `test` in the database `database.sqlite3`: (It works for `SQLite` and with the modifications descripted bellow for `MySQL` and `PgSQL`)
```php
require_once '.env.php';
require_once __DIR__ . '/vendor/autoload.php'; # here put the path to the file `autoload.php`
$response = [];

$connection = new Connection\SQLite(); # or Connection\MySQL() or Connection\PgSQL

$result = $connection->select('test', '`text`');

while ($res = $connection->nextResult($result)) # if you're using PgSQL write this: foreach ($result as $res)
	$response[] = $res['text'];

$connection->close();

echo json_encode($response);
```
**Warning:** don't forget to add the consts of the class that you're using ([MySQL](https://github.com/TiagoCavalcanteTrindade/Connection/wiki/MySQL-constructor#Antipatterns), [PgSQL](https://github.com/TiagoCavalcanteTrindade/Connection/wiki/PgSQL-constructor#Antipatterns), [SQLite](https://github.com/TiagoCavalcanteTrindade/Connection/wiki/SQLite-constructor#Antipatterns)) in the file `.env.php`.
## Antipatterns
* Don't use `$res = $connection->nextResult($result)` if you're using `MySQL` or `SQLite`.
* If you're using `PgSQL` put the result of the select in a var (use the code bellow:
  ```php
  foreach ($this->connection->select('test') as $res)
	$results[] = $res['text'];
  ```
  )