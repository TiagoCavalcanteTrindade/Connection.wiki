The `numRows` method of the class `Connection\MySQL` is the following:
```php
numRows(\mysqli_result $result) : int
```
The `numRows` method of the class `Connection\SQLite` is the following:
```php
numRows(\SQLite3Result $result) : int
```
This function return the number of rows of a SQL query.  
It receives 1 param.  
**1<sup>st</sup> param** the result that you want to know the number of rows.