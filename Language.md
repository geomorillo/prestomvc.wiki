Language class
=================
The language class provides useful functions for internationalization of your application
using parameters inside your translation files.
The framework uses ISO 639-1 Language Codes for naming of translations files and the DEFAULT_LANG constant.

## Setup
- First go to app/config/config.php and set your language code inside the define("DEFAULT_LANG", "es"); 
the default language code is spanish right now.

## Translation files

Create your translation files following the same file format inside the folder `app/languages/` 
currently presto has 3 languages available English (en) , Spanish (es), Dutch (nl) so there are 3
files in the folder.

For example the en.php file has an array with 1 translation string.
```
//en.php
return 
[
    "bienvenido" => "Welcome to {title} {version}"
];
```
The es.php and nl.php has a similar file format however all have their own translation set

```
//es.php
return 
[
    "bienvenido" => "Bienvenido a {title} {version}"
];
```
```
//nl.php
return 
[
    "bienvenido" => "Welcom naar {title} {version}"
];
```
You can add more translations adding more elements to the arrays, the {title} and {version} "tags" means
that they will be replaced by a parameter defined by you, and the "bienvenido" string will be the id you will
pass to the Language class so it can be translated. You can add your {custom} tags to your strings at your
convenience.

## Using the class

Inside you controller... The function translate will receive and id "bienvenido" and the params "PrestoMvc", "1.4"
wich will replace the tags {title} and {version} and return the correct translation using the DEFAULT_LANG constant.

```
namespace app\controllers;

use system\core\Controller;
use system\core\Language;

class Main extends Controller
{

    public function index()
    {
        $data["bienvenido"] = Language::translate("bienvenido", ["PrestoMvc", "1.4"]);
        echo $this->view->render("main/index", $data);
    }

}
```
if you need to change the translation language use the function setLang like this:

```
Language::setLang("en")->translate("bienvenido", ["PrestoMvc", "1.4"]);
```
