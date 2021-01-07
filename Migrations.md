If you want to isolate the creation of the tables in your project use `migrations`.

## What's it
The `migrations` is a `design pattern` where you isolate the creation of the tables.

## [Binary](https://github.com/TiagoCavalcanteTrindade/Connection/wiki/Binary)
The binary is used to execute the migrations from the console

## Class
See [run](https://github.com/TiagoCavalcanteTrindade/Connection/wiki/run) and [back](https://github.com/TiagoCavalcanteTrindade/Connection/wiki/back)

## Difference between binary and class
Use will use the binary when you aren't executing the migrations inside `tests` and the class is for when you're executing the migrations inside `tests`

## Warnings
* This is the **unique** place that the connection is closed automatically.

## Antipatterns
* Don't put the migrations in the folder `migrations`