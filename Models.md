Models
=================

The model in Prestomvc, represents the information that the systems manages, where we can find methods to
access to the data and then is passed to the controller that the view needs to presents.

The framework allows to create 2 types of Models, normal models that uses Presto's `Database` class and 
NotOrm models that uses NotOrm library (http://www.notorm.com/) wich allows us to work easily with table relations
with great performance.

# PrestoMvc's Model 

This is the default way to create models which uses the included Database class, when you create this type you will
have access to Database's api which you can read in the docs . Inside the model you have available the $db 
object that has the connection with the database. 


```php
namespace app\models;
use system\core\Model;
class Test extends Model
{
    public function myData(){
        return $this->db->table("mytable")->select();
    }
}
```

# NotOrm's Model

This the recommended way when working with table relations, here you hava access to NotOrm's api, you can find the 
docs with some examples inside the wiki or in NotOrm's website http://www.notorm.com/#api, also in this model you 
have available the $db object that has the connection with the database.
```php
namespace app\models;

use system\core\NotOrmModel;

class Test extends NotOrmModel
{

    function printUserList()
    {
        foreach ($this->db->users() as $list) { // gets the users's table data
            echo "$list[name] $lista[age]<br>"; // prints the name and age
        }
    }

    function getUserList(){
        return $this->db->users();
    }
}
```
# Models and Controllers
In this example i will be using the before defined Test NotOrm model

```php
namespace app\controllers;

use system\core\Controller;
use system\core\View;

class Main extends Controller
{

    public function index()
    {
        $themodel = new \app\models\Test();

        $data['users']= $themodel->getUserList();
        
        echo View::render("myview", $data);
    }

}

```