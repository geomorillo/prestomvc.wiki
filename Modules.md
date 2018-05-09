# Modules

"Modular programming is a software design technique that emphasizes separating the functionality of a program into independent, interchangeable modules, such that each contains everything necessary to execute the desired functionality".

Then prestomvc treats any application you write in the /app folder as a module once you copy it to the modules folder, However this needs some changes related to namespaces.

Any module needs to follow the same folder structure inside the /app folder for example if we created a module called dashboard we should do it in this way:
```php
/modules/dashboard/
/modules/dashboard/controllers
/modules/dashboard/models
/modules/dashboard/views
```
## Configuration

You can enable and disable modules inside the /modules/modules_config.php file, following the example with the dashboard module:

```php
<?php

return [
    "dashboard"=>[
        "path"=>"dashboard"
    ]
];
```


## Routes
As in any presto app there is a **modules/dashboard/routes.php** file where the module's routes should be made with the module path included

```php
$router->get("mymodule","modules\dashboard\controllers\Dashboard@index");
```
This new route "mymodule" will act as any other route in your main application so for example when calling the module you should do it like this https://mydomain/mymodule

Note: Short routes are not supported for modules.

## Namespaces

Controllers should have the module folder included in their namespace
```php
namespace modules\dashboard\controllers;

use system\core\Controller;

class Dashboard extends Controller
{

    public function index()
    {
        echo $this->view->render("y");
    }

}
```