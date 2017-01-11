#Packages


Packages in the just-core ecosystem are meant to be simple/small extensions to the core platform. Package management is handled by [Composer](https://getcomposer.org/) and all public just-core packages are [registered](https://packagist.org/packages/just-core/) with [Packagist](https://packagist.org).




####Directory Structure:
The Packages from just-core follow a specific structure according to the functionality they provide.
 * the `SERVICES` will almost always be provide unless the package is specifically providing functionality for the transport/presentation layer only
 * the `API` directory will be supplied when the package requires an example API 
  - in this case the API path MUST be available in a context that allows the execution of PHP (HTTP, CLI)
   * it is expected this will be treated as a stub and copied into the main application repository to be modified
 * if there is a file with the mask CONFIG.AUTOLOAD.[name].[global/local].php 
  - it is expected this will be treated as a stub and copied into the main application repository under CONFIG/AUTOLOAD 
    * see [application-configuration](https://github.com/CHGLongStone/just-core-stub/wiki#application-configuration)
* if there is a file with the mask [name].example.php it will give an example of the package usage
* The packages namespace will be defined by the packages context within the just-core environment

```
    [package name]/
        API/ 
            index.php 
        SERVICES/
            [service name].service.php
            [service name].entity.php
        composer.json
        CONFIG.AUTOLOAD.[name].[global/local].php
        [name].example.php
        README.md
```    
    The full path being something like:
    /var/www/JCORE/PLUGINS/OpenIDClient/CLASS/OpenIDClient.class.php
