The `close` method of the classes `Connection\MySQL` and `Connection\SQLite` is the following:
```php
close() : void
```
This method is **necessary** for security!  
Don't forget to put this method before of your file's end. 
## Antipatterns
* If you are using PHP for back-end put this method before of the `echo json_encode($response);` or similar.