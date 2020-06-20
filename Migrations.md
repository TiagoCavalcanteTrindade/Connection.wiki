If you want to isolate the creation of the tables in your project use the `migrations`.

## What's it
The `migrations` is a `design pattern` that you isolate the creation of the tables.

## How to use
Before init you need to create the folder `migrations` (or another name if you prefer).  
After this execute the command below:
```bash
composer exec connection new posts
```
The generated file will be equal this:
```php
<?php
	require '../vendor/autoload.php';

	$connection = new Connection\SQLite('databases/database.sqlite3');

	$run = function() use ($connection) {
		$connection->create('posts', [
			'text' => 'TEXT'
		]);
	};

	$back = function() {
		$connection->drop('posts');
	};
?>
```
After you edit this file run the command below to execute the `migration`:
```bash
composer exec connection run posts
```
And if you want to rollback the `migration` run the command below:
```bash
composer exec connection back posts
```

## Commom issues
* `Script connection handling the __exec_command event returned with error code 255`
  This error occurs because the option that you selected isn't valide or a option is missing.