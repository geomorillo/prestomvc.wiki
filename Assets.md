# Assets (Incomplete)

With assets you can add life to your application, images, css, javascript are an example of assets supported by PRESTOMVC and can use in your project, the Assets class has an api that you can use to simplify including these static files, normally you can put them inside the app/assets folder and call them in a view, template or a controller.
The whole point of having this is that you can define routes (views) with different javascript or css inside the controller, or template.

## The assets config file

The first thing you have to do is edit your assets.php config file inside the app/config/assets.php, here is a typical example:

```php
use system\core\Assets;

$assets = [
    "bootstrapcss" => "css/bootstrap.min.css",
    "styles" => "css/styles.css",
    "logo1" => ["images/logo.png", "title= PRESTO MVC class= img-responsive imagen width=130 height=25"],
    "logo2" => ["images/logo.png", "title= PRESTO MVC  width=130 height=25"]
];
Assets::add($assets);
// group by name only extension js, and css.
$js = ["js" => [ "js/jquery.min.js", "js/bootstrap.min.js"]];
Assets::group($js);

```

**_Obviously the Assets class is optional and you can add images, css, and javascripts like you normally do in any html application_**

## Assets::get method

## Assets::getAll method

## Assets::add method

## Assets::group method

## Assets::addToGroup method




