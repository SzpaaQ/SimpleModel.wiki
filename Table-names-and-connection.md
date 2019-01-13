### Table name will be lowercase of class name
class Users will be associated to users table
* You can change table name associated to class by overriding static method **getSource()**

`public static function getSource() { return 'prefix_users'; }`
* You can add prefix to all table names giving it as parameter with array to **_setDB()** method or define it before connection like this:

`Model::$pref = '[your prefix]'`


## You can connect using static method **_setDB()**
### METHOD 1: By parameter use an array
* required: **host**, **name**, **user**, **pass**
* optional: **port** - default none, **charset** - default utf8, prefix - default none

`Model::_setDB(`

    array(

        'host' => 'localhost',

        'name' => 'dev_crm',

        'user' => 'szpak',

        'pass' => 'x',

        'charset' => 'utf8',
    )
`);`

### METHOD 2: By giving instance of PDO as parameter
`$pdo = new \PDO(
    'mysql:host=localhost;dbname=dev_crm;charset=utf8',
    'szpak',
    'x'
)`