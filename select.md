The `select` method is the following:
```php
select(string $from, array $what = ['*'], array $where = []) : array
```
It receives 1 to 3 params.  
**1<sup>st</sup> param** the `table` that you're selecting from.  
**2<sup>nd</sup> param** the `rows` that you're selecting.  
**3<sup>rd</sup> param** the `filter` that you want to use.

## Samples
* ```php
  foreach ($connection->select('posts', ['title']) as $result) {
      echo $result['title'];
  }
  ```
* ```php
  # select the post where or
  # * the title is equal to LATEST
  # * its title contains the word `searching` and its body contain the word `searching`
  foreach ($connection->select('posts', ['title', 'body'], [['=', 'title', 'LATEST'], 'OR', ['LIKE', 'title', 'searching'], 'AND', ['LIKE', 'body', 'searching']] as $result) {
      echo $result['title'];
      echo $result['body'];
  }
  ```

## Antipatterns
* Don't put the 2<sup>nd</sup> param, or put it with the value `['*']`.