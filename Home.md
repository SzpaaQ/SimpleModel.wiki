Welcome to the SimpleModel wiki!

***
Usage:
1. Database Connection:
* * a) use Pdo as Parameter
* * b) use array as parameter (required: **host**, **name**, **user**, **pass**, optional: port - default none, charset - default utf8)

`Model::_setDB(array(
    'host' => 'localhost',
    'name' => 'dev_crm',
    'user' => 'szpak',
    'pass' => 'x',
    'charset' => 'utf8',
));`

***
2. Table names will be lowercases of class name for example class **Users** will use table **users**
3. You can use prefix for tables with two ways:
`// for each class use method **getSource()** and return real name for table or before connection use Model::$pref = '[your prefix]'
// with method getSource:
class Users extends Model {
    public function getSource(){
        return 'prefix_users'; 
    }
}
// using predefinition in this case all classes extends Model class will user table with prefix
Model::$pref = 'prefix_';
class Users extends Model{}
`