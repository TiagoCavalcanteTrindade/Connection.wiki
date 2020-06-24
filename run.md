The `run` method of the class `Connection\Migrations` is the following:
```php
run(string $migration)
```
This function execute a [migration](https://github.com/TiagoCavalcanteTrindade/Connection/wiki/Migrations#Whats-it)  
It receives 1 param.
**1<sup>st</sup> param** the `migration file` that you're executing.
### Sample
```php
Connection\Migrations::run('migrations/posts.php');
```