The `close` method is the following:
```php
close() : void
```
It receives 0 params.  
This method is **necessary** for security!  
Don't forget to put this method before of your file's end.

## Samples
* ```php
  <?php
  	$connection->close();
  ?>
  ```

## Antipatterns
* If you are using PHP for back-end put this method before of the `echo json_encode($response);` or similar.