# Routing

The framework can manage the routes with the file `routes.php`. You can find this file on the folder `app/routes.php`.

The file will contain all routes in your application:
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
The **first parameter** will obtain the route that will be requested by the client,  the **second parameter** represents the controller's name and its method. Like this : app\controllers\\*Controller@function*

## Short routes
If you are sure you will have all your clases inside de *app\controllers\\* folder then you dont need to specify its path instead just use the shorthand version.
```
$router->get("/","Main@index");
``` 
## Http Verbs 

Presto supports these verbs GET,POST,PUT,DELETE,ANY example:

$router->get("/","Main@index");
$router->post("/","Main@index");
$router->put("/","Main@index");
$router->delete("/","Main@index");
$router->any("/","Main@index");  // this should allow to connect to any http verb

## Adding some routes to your application

Then if you want to add a route for view a form to login, you will have to do it like this:
```
/* You need to define the method (GET or POST)
 * Then you will have to define the controller app\controllers\(Your Controller)
 * Finally the function (Login)
 */

$router->get("login", "app\controllers\Main@login");
```
## Parameters inside a route

You can give or pass parameters inside your route to a function, currently supported:
```
[:any] -> accept all characters including special chars like /*-+{ñ)(
[:num] -> only numbers
[:all] -> should receive any alphacharacter excluding special chars like * ( , ñ
```

```
$router->get("clients/[:any]/edit", "app\controllers\Main@edit");
$router->get("clients/[:any]/remove", "app\controllers\Main@remove");
$router->get("clients/remove/[:any]", "app\controllers\Main@remove");
```


## Closures routes

You can add routes with callback functions or closures. This will allow you to add functions or render some views without need a controller. An example:

```
$router->get("test", function() {
        $view = new View()
	echo $view->render("main/test");
});
```
By this route you will be able to render the view `test`, this file is inside of folder `app/views/main`.

Or if you want to return some value or text, just do:

```
$router->get("hello", function() {
	return "Hello World!";
});
```
## Middleware Routing
Middleware routing allows you to define custom names for your middleware function so you can override the default function names "before" and "after" that are inside the controller, and this middleware will only execute on this route.
```
$router->get("clients/[:any]/edit", "app\controllers\Main@edit","mybefore","myafter");
```