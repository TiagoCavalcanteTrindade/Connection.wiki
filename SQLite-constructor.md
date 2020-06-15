The constructor of the class `Connection\SQLite` is the following:
```php
__construct(string $database = DATABASE)
```
It receives 0 to 1 param.  
**1<sup>st</sup> param** the `file` of the SQLite database.
## Antipatterns
* Put the params of the constructor in the constructor, the preferable is put in the file `ENV.php` and require this file in the main file.
* The `file` of the SQLite database doesn't end with `.sqlite3`.