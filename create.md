The `create` method of the classes `Connection\MySQL`, `Connection\PgSQL` and `Connection\SQLite` is the following:
```php
create(string $table, array $columns) : void
```
It receives 2 params.  
**1<sup>st</sup> param** the `table's name` that you're creating.  
**2<sup>nd</sup> param** the `table's columns` that you're creating.

## Samples
```php
# requires
require 'vendor/autoload.php';
require '.env.php';

# connect in the database
$connection = new Connection\SQLite();

# create the table `posts` with the fields `title` and `text`
$connection->create('posts', [
	'title' => 'TEXT',
	'text' => 'TEXT'
]);

# close the connection (necessary for security)
$connection->close();
```
**Warning:** don't forget to add the const DATABASE in the file `.env.php`.