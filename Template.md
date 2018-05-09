The templates are the way to apply different styles or designs to your application. Trough this class you can decide what design need to use for an specific page.

To use templates, you have to modify the default template, which is in **app/templates/default**... There you'll find the header.php and footer.php files, wich define the page's design with **HTML, CSS and Javascript language**.

## Default Template

This folder has the main template just in case that you don't select one.

To select your template you need to write in your controller the next code:

```php
$this->view->useTemplate("yourtemplate");
echo $this->render("main/login");
```

To be efficient you can do the next:

```php
echo $this->view->useTemplate("yourtemplate")->render("main/login");
```

And that will be the same that the previous code but in just one line.


## Create Templates

To create templates you need to go to **app/templates** and create a new folder with the name of your design, then have to create two (2) files inside, named **header.php** and **footer.php**. Finally, write your code inside your files before created.

## Partials

The partials are extract of code that you can implement wherever you need to. To use partials just need to create the file inside your template folder:

1. Inside your template folder just need to create the file with the code that you need to use.

2. Create the partial inside your **Controller**, as follows:

The function only need to parameters **path or route** and **data**, but the last is an opcional parameter.

```php
$this->data['navbar'] = $this->view->partial("templates/default/navbar");
```
This means that the array data contains your partial inside the navbar variable.

**NOTE**

> _Navbar_ is the file that you previously had to created, insisde that file is your code or extract of code to implements and re-use in your views through **render** function with the variable `$this->data['navbar']`.

```php
$this->view->render('main/login', $this->data);
```

As you can see the ender function take two (2) parameters, the path or route and the data, this case the Navbar file or code extract.

## Conclusion

You can have all the templates that you need, and only need to create folders with a header and footer inside the route **app/templates**.

To use the templates only need to use the function **useTemplate("nameofyourtemplate")** before to call the **render** function.

Finally, if don't want to use an template you can modify the **default folder or template** deleting its contents.