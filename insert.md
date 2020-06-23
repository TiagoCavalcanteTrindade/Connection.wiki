The `insert` method of the classes `Connection\MySQL`, `Connection\PgSQL` and `Connection\SQLite` is the following:
```php
insert(string $table, string $what, string $values) : void
```
It receives 3 params.  
**1<sup>st</sup> param** the `table` that you're inserting in.  
**2<sup>nd</sup> param** the `row` that you're inserting in.  
**3<sup>rd</sup> param** the `values` that you're inserting.

### Sample
```php
$connection->insert('posts', 'title, text', '"foo", "bar"');
```
## Commom issues
```markdown
Return value of `Connection\SQLite::select()` must be an `object`, `bool` returned
```
or 
```markdown
Return value of `Connection\MySQL::select()` must be an `object`, `bool` returned
```
These errors occur because the table of the `select` doesn't exists.