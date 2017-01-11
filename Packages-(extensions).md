#Packages


Packages in the just-core ecosystem are meant to be simple/small extensions to the core platform. Package management is handled by [Composer](https://getcomposer.org/) and all public [just-core packages](https://packagist.org/packages/just-core/) are registered with [Packagist](https://packagist.org).


The package structure is set up to 

that requires plugins to follow a specific name space.

####Directory Structure:

```
    [package name]/
        CLASS/
            [plugin name].class.php

    OpenIDClient/
        CLASS/
            OpenIDClient.class.php - the service class
            OpenIDProviders.class.php - a support class
```    
    The full path being something like:
    /var/www/JCORE/PLUGINS/OpenIDClient/CLASS/OpenIDClient.class.php
