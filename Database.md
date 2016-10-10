Database class
=================
This is Presto's predetermined class wich uses PDO extension for connecting
securely to any database, and it uses diferent methods that acts as a query builder, 
only allows one connection to the database server.
# Database Setup.
In order to setup the connection details to the database go to the file app\config\database_config
wich is self explaining, and edit it.
#### Using the class
Include it on top of your controller class.
use system\database\Database;

Store the object in a variable.
$db = Database::connect();

### table()  select() :
 - select all data from `test` table :
    ```php
    $allData = $db->table('test')->select();
    
    print_r($allData);
    ```
- select `id`, `name`, `email` fro all users from `users` table
    ```php
    $coustomFields = $db->table('users')->select(['id', 'name', 'email']);
    
    print_r($coustomFields);
    ```
    
### where() :

- select `post` where its `id` is equal 5
    ```php
    $post = $db->table('posts')->where('id', '=', 5)->select();
    // or
    $post = $db->table('posts')->where('id', 5)->select();
    // Custom fields
    $post = $db->table('posts')->where('id', 5)->select(['id', 'title', 'body']);
    ```
    
### multiple where() :

    ```php
    $post = $db->table('posts')
    ->where('vote', '>', 5)
        ->where('visetors', '>', 200)
        ->select();
    // Custom fields
     $post = $db->table('posts')
        ->where('vote', '>', 5)
        ->where('visetors', '>', 200)
        ->select(['id', 'title', 'body']);
    ```
    you can use `where` chaining it to infinite

### whereBetween() likeWhere() orWhere() :

- whereBetween() :
    ```php
    $db->table('posts')
        ->whereBetween('data', [$start, $end])
        ->select();
    ```
- likeWhere() :
    ```php
    $db->table('users')
        ->likeWhere('name', 'mohammad')
        ->select();
    ```
- orWhere() :
    ```php
    $db->table('posts')
        ->where('id', 5)
        ->orWhere('id', 3)
        ->select(['title', 'body']);
    ```
### first() :

```php
 $db->table('posts')
        ->where('id', 5)
        ->orWhere('id', 3)
        ->first();
```
all examples above you can replace `select` with `first` to get only first row selected.

### find() :

find where `id`
```php
$db->table('users')->find(1);
// SELECT * FROM `users` where `id` = 1
```
### insert() :

insert new user to `users` table:
```php
$db->table('users')
    ->insert([
        'name' => 'mohammad',
        'email' => 'mohammad@email.com',
        'password' => 'secret',
    ]);

```
insert new post to `posts` table:
```php
$db->table('posts')
    ->insert([
        'title' => 'my post title',
        'body' => 'post body and description',
        // ....
    ]);
```

### update() :
if we need to update user name to 'ali' where his id is 5 :
```php
$db->table('users')
    ->where('id', 5)
    ->update([
        'name' => 'ali'
    ]);
```
update all posts title like (`test`) to (`this is a test post`)
```php
$db->table('posts')
    ->likeWhere('title', 'test')
    ->update([
        'title' => 'this is a test post'
    ]);
```
### delete() :
delete user has id 105
```php
$db->table('users')
    ->where('id', 105)
    ->delete();
```
delete all posts `voted < 2 ` and `visetors < 200 ` or `id is 2`
```php
$db->table('posts')
    ->where('vote', "<", 2)
    ->where('visetors', '<', 200)
    ->orWhere('id', 2)
    ->delete();
```

### limit() :
get first 10 rows
```php
$db->table('posts')
    ->where('vote',">", 3)
    ->limit(10)
    ->select();
```

### offset() :
get first 10 rows offset 3
```php
$db->table('posts')
    ->where('vote',">", 3)
    ->limit(10)
    ->offset(3)
    ->select();
```

### in() :

```php
$db->table('posts')
    ->in('id', [1, 2, 3, 4, 5])
    ->select();
```

### notIn() :

```php
$db->table('posts')
    ->notIn('id', [1, 2, 3, 4, 5])
    ->select();
```

### error() :

Returns the last error after an insert, select, delete, update

```php
$db->table('posts')
    ->notIn('id', [1, 2, 3, 4, 5])
    ->select();
$db->error();
```

### lastInsertId() :

Returns the last inserted id 

```php
$db->lastInsertId()
```

### count() :

Count the results returned

```php
$db->table('posts')
    ->notIn('id', [1, 2, 3, 4, 5])
    ->select();
$db->count();
```
### query() :

Executes a raw sql query

```php
$select = "SELECT * from mytable";
$db->query($sql);
```
