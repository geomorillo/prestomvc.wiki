# Paginator

This helper allow you to save up many lines of code. You don't need to write code to print your records, only with the name of your table, you will be able to print it.

## Controller method

You need to write the next lines on your controller. Well, first the implement of the Paginator, and next the function. Example:

```php
use system\helpers\Paginator;

class Users extends Controller {
      
      public function index()
      {
            $data["users"] = Paginator::paginate([10, "yourtable"]);
            echo $this->render("users/index", $data);
      }

}
```

As you can see, the helper use the function `paginate()` and will receive an array as parameter. This array needs two variables. One of these will be the number of records that you want to see in your table, and the second parameter will be the name of your table, that had been created on your database. Finally as a summary:

* Implements the helper on your controller file.
* Call the function `paginate()`
* Pass the parameters that will be shown.
* Pass the data to your view.

## View pagination

Well, previously we saw the way to implements the paginator on your controller, but we're missing the most important part. This will be write your table and the respective pagination.

To do that, you have to go to your view and write the table HTML code. Next, you will have as a return of Paginator helper two arrays. These will be the records and pagination.

How to show them on my view. It's very simple. Just write your HTML code and inside of your code write the next lines.

```php
<?php
      foreach($users["queries"] as $user) {
            echo "<td>$user->name</td>";
            echo "<td>$user->password</td>";
      }

      echo $users["pagination"];
?>
```
The variable `["queries"]` means and bring the records of your table, and the `["pagination"]` obviously bring you the links to each page of records. These are the two parameters that Paginator Helpers will have like results.

On this way you will be able to see your table and his pagination.