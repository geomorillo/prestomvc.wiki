# TempData Class

This class allow you to storage messages or information that will be need in some route or view.
This create data temporarily until you get it back again in some controller, then it will be deleted.
The data is stored per session so it will be deleted only by the current session.

Here is an example
```php
use system\core\Controller;
use system\http\TempData;

class Test extends Controller
{
	public function index()
	{
		if(3 > 1) {
			TempData::set("mensaje_ok", "Number 3 is higher than number 1");
		}
		echo $this->view->render("test");
	}

	public function back()
	{
		$data["message"] = TempData::get("mensaje_ok");
		echo $this->view->render("test", $data);
	}
}
```

Note: Remember to implement the TempData Class in your controller or file. 
Always you have to set the data and then you get it back in your next method.