The `count` method is the following:
```php
count(string $from, array $what = ['*'], array $where = []) : int
```
It receives 1 to 3 params.  
**1<sup>st</sup> param** the `table` that you're counting from.  
**2<sup>nd</sup> param** what you're counting.  
**3<sup>rd</sup> param** the `SQL filter` that you want to use (SQL WHERE).

## Samples
* ```php
  $connection->count('posts');
  ```
## Antipatterns
* don't put the 2nd param, or put it with the value `['*']`.