Email class
=================

Email class is a wrapper to php's mail function with extended features.

# Sendind a simple email
First on top your controller include it with the use directive
and later create an object inside a function in your controller.

```
namespace app\controllers;
use system\core\Controller;
use system\core\Email;

class Test extends Controller
{
    function index()
    {
        $mail = new Email();
        $mail->to("geomorillo@someemail.com", "Jhobanny Morillo")
                ->subject("This is a test")
                ->from("me@someemail.com", "Me")
                ->cc("me2@someemail.com", "Carbon copy someone")
                ->message("This is a simple email sent by PRESTOMVC");
        $send = $mail->send();
        
        if($send){
            echo 'Mail send succesfully';
        }else{
            echo 'Could not send email';
        }
    }

}
```
# Sending a simple email with attachment
```
 $mail = new Email();
        $mail->to("geomorillo@someemail.com", "Jhobanny Morillo")
                ->subject("This is a test")
                ->from("me@someemail.com", "Me")
                ->cc("me2@someemail.com", "Carbon copy someone")
                ->message("This is a simple email sent by PRESTOMVC")
                ->addAttachment('images/myimage.jpg', 'mycat.jpg')
                ->addAttachment('zipped/dogs.rar');
                ->send();
```