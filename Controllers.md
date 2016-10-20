# Controllers

Contollers are the core of you application in there you put your bussiness logic and connect your view with the data (models).
The controller class is an abstract class and has an `index()` function that you must implement if not it will throw an error,
View instance is avalliable that can be used for rendering views into the client.

## Views and controllers

An example of a controller, this will show you how to print a view from your controller:

```php
use system\core\Controller;

class Test extends Controller
{
	public function index()
	{
		echo $this->view->render("yourview");
	}
}
```

If you want to pass some data to your view use the $data variable as shown, the `name` variable will be avaliable
inside your view.
```php
use system\core\Controller;

class Test extends Controller
{
	public function index()
	{
		$data["name"] = "PrestoMVC"
		echo $this->view->render("yourview", $data);
	}
}
```

## Middleware and controllers

If you defined a middleware inside the route, you will have to create the functions from the passed names or else you can create 
the default `before()` or `after()` functions in your new controller but those will be allways executed an all routes.
```php
use system\core\Controller;

class Test extends Controller
{

	public function before()
	{
		// "This code will be executed before the index function!";
	}

	public function index()
	{
		echo $this->view->render("yourview");
	}

	public function after()
	{
		//  "This will be executed after the index function has executed!";
	}
}
```

## Database and controllers

If you want to search some data in your DB, you just need to use the Database class 

```php
use system\core\Controller;
use system\database\Database;

class Test extends Controller
{
	// Variable for instanciate the database just one time
	private $database;

	public function __construct()
	{
		parent::__construct();

		// The connection info will be passed to the $database variable
		$this->database = Database::connect();
	}

	public function index()
	{
		// Gets all data from test table 
		$data["test"] = $this->database->table("test")->select();

		// Render the view and pass the data to the view
		echo $this->view->render("yourview", $data);
	}
}
```

## Helpers and controllers

There are avaliable helpers that you can use, just call it on top with the use directive.

```php
use system\core\Controller;
use system\helpers\Paginator;

class Test extends Controller
{
	public function index()
	{
		// Gets the data in my variable $test (In view) and execute the method paginate of my Helper Paginator
		$data["test"] = Paginator::paginate([10, "mytable"]);

		// Send the data to my view
		echo $this->view->render("myview", $data);
	}
}
```

