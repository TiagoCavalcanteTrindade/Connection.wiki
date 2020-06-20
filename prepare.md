The `prepare` method of the class `Connection\SQLite` is the following:
```php
prepare(string $type) : \SQLite3Stmt
```
This function return the next row of a SQL query, this is also necessary if you query have 1 row.  
It receives 2 to 4 params.  
**1<sup>st</sup> param** the `type of the SQL query` that you want to do. It can be one of the following values:
```php
Connection\queryTypes::SELECT
Connection\queryTypes::COUNT
Connection\queryTypes::INSERT
Connection\queryTypes::CREATE
Connection\queryTypes::DROP
Connection\queryTypes::TRUNCATE
Connection\queryTypes::DELETE
```
If you want to do a `SELECT` the other params (there'll be 1 to 3 other params) will be the following:  
**2<sup>nd</sup> param** the `table` that you're selecting from.  
**3<sup>rd</sup> param** the `rows` that you're selecting.  
**4<sup>th</sup> param** the `SQL filter` that you want to use (SQL WHERE).

If you want to do a `COUNT` the other params (there'll be 1 or 2 other params) will be the following:  
**2<sup>nd</sup> param** the `table` that you're counting from.  
**3<sup>rd</sup> param** the `SQL filter` that you want to use (SQL WHERE).

If you want to do a `INSERT` the other params (there'll be 3 other params) will be the following:  
**2<sup>nd</sup> param** the `table` that you're inserting in.  
**3<sup>rd</sup> param** the `row` that you're inserting in.  
**4<sup>th</sup> param** the `values` that you're inserting.

If you want to do a `CREATE` the other params (there'll be 2 other params) will be the following:  
**2<sup>nd</sup> param** the `table's name` that you're creating.  
**3<sup>rd</sup> param** the `table's columns` that you're creating.

If you want to do a `DROP` the other params (there'll be 1 other param) will be the following:  
**2<sup>nd</sup> param** the `table` that you want to delete.

If you want to do a `TRUNCATE` the other params (there'll be 1 other param) will be the following:  
**2<sup>nd</sup> param** the `table` that you want to delete all rows.

If you want to do a `DELETE` the other params (there'll be 2 other params) will be the following:  
**2<sup>nd</sup> param** the `table` that you're deleting from.  
**3<sup>rd</sup> param** the `SQL filter` that you want to use (SQL WHERE).

## Samples
```php
# requires
require 'vendor/autoload.php';
require '.env.php';

# connect in the database
$connection = new Connection\SQLite();

# prepare a select from `posts`
$result = $connection->prepare(Connection\queryTypes::INSERT, 'posts', 'title, text', 'title="foo", text=:text');
$result->bindValue(':text', 'Hello, \'world!\'');
$result execute();

# close the connection (necessary for security)
$connection->close();
```
**Warning**: don't forget to add the const DATABASE in the file `.env.php`.