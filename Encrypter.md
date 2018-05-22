Encrypter Class
=================
The encrypter class allows to increase security on your application when you
want to create a password, generate a random string and other things.
# Setup
First edit the variable  define('ENCRYPT_KEY', "IeT5aprlRw7pImmU73T89tNyk0cOSrkA"); 
on the file app/config/config and put a random encrytion key it will be used as
key to encrypt your data on your application.

This variable already has a default value don't forget to change it since it will be used
for decrypting your data.
Or generate a new key with the Key helper then paste the generated text in the ENCRYPT_KEY
#### Using the class
Include it on top of your controller class.
```
use system\core\Encrypter;
```
# encrypt() :
For encrytion use it like this
```
$data = "hello world"
$encData = Encrypter::encrypt($data); //the class will return the encrypted data
```
# decrypt()

The payload will be decrypted
```
$decData = Encrypter::decrypt($payload);
```
# get_random_bytes()

Will generate random bytes 
```
$lengh = 32; 
$bytes = get_random_bytes($lenght); 
```

**Using the key helper**

```
    public function key() {
        echo Key::generate();
    }
```
