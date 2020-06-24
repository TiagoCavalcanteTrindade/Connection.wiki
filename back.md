The `back` method of the class `Connection\Migrations` is the following:
```php
back(string $migration)
```
This function rollback a [migration](https://github.com/TiagoCavalcanteTrindade/Connection/wiki/Migrations#Whats-it)  
It receives 1 param.
**1<sup>st</sup> param** the `migration file` that you're rollbacking.
### Sample
```php
Connection\Migrations::back('migrations/posts.php');
```