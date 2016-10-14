# Routing

The framework can manage the routes with the file `routes.php`. You can find this file on the folder `app/routes.php`.

The file will contain all routes of your application. This file contains:
```
namespace app;
use system\core\View;
/*
 * Adding new routes.
 * 
 * $router->get($route, $action)
 * 
 * string @route get the uri
 * string @action get namespace and controller split by "@" then method from class controller
 */

$router->get("/","app\controllers\Main@index");
```
The line `$router->get("/","app\controllers\Main@index");` get the two parameters. The **first parameter** will obtain the route that will be request by the client, and finally the **second parameter** obtain the controller name and the respective method.

## Adding some route to your application

Then if you want to add a route for view a form to login, you will have to do:
```
/* You need to define the method (GET or POST)
 * Then you will have to define the controller app\controllers\(Your Controller)
 * Finally the function (Login)
 */

$router->get("/login", "app\controllers\Main@login");
```
## Parameters inside a route

You can give or pass parameters inside your route. If you want to edit or remove some client, you will have to code it like this:

```
$router->get("/clients/(:id)/edit", "app\controllers\Main@edit[id]");
$router->get("/clients/(:id)/remove", "app\controllers\Main@remove[id]");
```
Throught this routes, you will be able to edit or remove some client from your database, obviously you need to define your controller properly with your tables from your database.

## Closures routes

You can add routes with callback functions or closures. This will allow you to add functions or render some views without need a controller. An example:

```
$router->get("/test", function() {
	echo $this->view->render("main/test");
});
```
By this route you will be able to render the file `test.php`, this file is inside of folder `app/views/main`.

Or if you want to return some value or text, just do that:

```
$router->get("/hello", function() {
	return "Hello World!";
});
```