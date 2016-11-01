# Views

Through views you can render everything in your browser. Besides you can have differents layouts or templates to print your data.

To start you have a default template which use bootstrap as main css framework. But you can change it and create some news templates for your application.

## Views and controllers

Well, but how works the views and templates ?. Let's start with an example:

```php
use system\core\Controller;

class Main extends Controller
{
	public function index()
	{
    $data["test"] = 1;
		echo $this->view->render("myview",$data);
	}
}
```

As you can see the variable `$this->view` wich if available from the Controller class, the function `render($path, $data)` which receive two parameters $path and $data.

* `$path` means the route of your view, so this lacated in `app/views`. There you can create folders with views.
* The `$data` variable means all strings, objects or arrays are passed an are available in your view. 

Finally, you need to create the file `myview.php` inside the route `app/views`.

## Views and routes

If you want to print or show something quickly, use a route in `routes.php` file. Just write a callback with the view that you want to show:

```php
namespace app;
use system\core\View;

$router->get("page", function() {
	$view = new View();

	$view->render("mypath");
})
```

Note: You need to instanciate the view class in a variable. Then you have to call the render method. Well is simple, on that way
you don't have to create a controller for a simple view.

## Views and templates

Initially we mentioned the templates. Well, the use of templates is very important because you can create many templates for your application
and use it in different times or parts of it.

Let's see how to create some templates.

1. First you have to go to `app/templates` and create a folder with the name that you want for your new template.
2. Create two files inside it. `header.php` and `footer.php` and code it with HTML, CSS and JAVASCRIPTS.
3. If you need to include some static files in your `header.php` or `footer.php` then go to Assets documentation.
4. Go to your controller and implement the template like : `$this->view->useTemplate("myfolder")->render("myview");`.


```php
use system\core\Controller;

class Main extends Controller
{
	public function index()
	{
		echo $this->view->useTemplate("myfolder")->render("myview");
	}
}
```

Note: As you can see the new method that we used is `useTemplate($template)`. This function set the template to use for render with your view and 
the parameter is the name of your template's folder.