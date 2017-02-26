In particular situations, some errors might occur.

## Application not found
**Error message:** `Fatal error: Class 'Zend\Mvc\Application' not found in \public\index.php on line 14`  
**Occurs on:** Pulling from the master branch.  
**Reason:** The environment variable `APP_ENV` has not been set correctly.  
**Explanation:** The application loads a different configuration file in `\index.php` depending on whether the application is in a development or in a production environment. The environment variable `APP_ENV` is used for indicating the environment that the application is run in.  
**Solution:** Uncomment line 19 in `\public\.htaccess` for setting the environment variable `APP_ENV` to `development`. 

