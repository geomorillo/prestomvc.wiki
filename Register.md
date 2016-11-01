# Register Class

Through this class we can add to our application some libraries or compatible dependencies.

Besides libraries we implement the modules folder. This will allow you to add differents modules for your application.

## Adding libraries

In order to add libraries you need to follow these steps, but remember maybe not all libraries can be compatible with presto.

* Go to `config` folder and edit `registerlib.php` file.
* Create an associative array with your library's name.
* Create a variable named `path`
* Go to `system/libraries` and create a folder with the name of the defined folder in this case phpexcel
* Add the files to your library's folder
* If you want to create a callback function, just name a variable `callback` and make your function

Example:

```php
return [
    "phpexcel" => [
        "path" => LIB_PATH . "phpexcel" . DS . "PHPExcel.php",
        "callback" => function() {
            // Your function
        }
    ],
    "yourlibrary" => [
		"path" => LIB_PATH . "folderlibrary" . DS . "ClassLibrary.php",
		"callback" => function() {
			// Your function
		}
    ]
];
```

you can import your library on your class with `use PHPExcel`