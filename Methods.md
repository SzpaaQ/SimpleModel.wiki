### static Model::find( mixed $array )
Description:
* Search in db and return array of objects

Params:
* mixed **$array** - array or numeric or string

Array Values
* **$array[0]** string - query. example: `car_id > :id`
* **$array['bind']** array - array of bind parameters. example `array('id' => 12)` or `array(':id' => 12)`
* **$array['limit']** int - how many results will be returned. example `10` will return 10
* **$array['order']** string - order field and type ascending or descending example `car_id DESC`
* **$array['group']** string - group by field
* **$array['page']** int - page number, works if limit is not defined
* **$array['perpage']** int - how many rows per page, works if page is given. Default 50 if not defined

Return Array
* Array filled with Objects

Usage


    $cars = Cars::find(
        
        array(
        
            'car_id > :id', // car_id bigger than bind parameter

            'order' => 'name ASC', // Order by name ascending

            'page' => 1, // page 1

            'perpage' => 10, // 10 per page, if not given it will be 50

            'group' => 'driver_id', // group by driver_id

            'bind' => array(

                'id' => 10 

            )

        )

    );

    $cars = Cars::find(

        array(

            'name like :name',

            'bind' => array(
                
                'name' => '%aston%'

            )

        )

    );



### static Model::findFirst( mixed $array )

Description:
* Search in db and return first object

Params:
* mixed **$array** - array or numeric or string

Array Values
* **$array[0]** string - query. example: `car_id > :id`
* **$array['bind']** array - array of bind parameters. example `array('id' => 12)` or `array(':id' => 12)`
* **$array['order']** string - order field and type ascending or descending example `car_id DESC`
* **$array['group']** string - group by field

Return Object
* Object of given class

Usage


    $car = Cars::findFirst(
        
        array(
        
            'car_id > :id', // car_id bigger than bind parameter

            'order' => 'name ASC', // Order by name ascending

            'bind' => array(

                'id' => 10 

            )

        )

    );

    $car = Cars::findFirst('car_id = 10');

    $car = Cars::findFirst(10) // car_id = 10


### Model::save()

Description:
* Save object to database, if it has auto_increment field property set it will update existing one, otherwise it will insert new row

Return mixed
* integer id on success or sql error on fail

Usage


    
    /** add new car */
 
    $car = new Cars();

    $car -> name = 'Aston Martin';

    $car -> driver_id = 10;

    $car -> color = 'black';

    $car -> save();


    /** Change color for existing car with id 10 */

    $car = new Car::findFirst(10);

    $car -> color = 'white';

    $car->save();

### static Model::setPrefix(string $prefix)

Description

* Set prefix for tables

Return null

Usage



    Model::setPrefix('moto_');    


### static Model::getSource()

Return

* string table name

### static Model::getAI()

Return

* string auto increment field name

### static Model::count(mixed $array)

Description
* Count rows

Return
* int row number

Usage:
* Same as find excluding limit, page and perpage from array


### static Model::_setDB(mixed $pdo)
Description 
* Declare pdo connection, Must be called before using any of object extending Model class

Params
* mixed 1. Array or PDO object (array keys: host, name, user, pass, port, charset, prefix)


### static Model::_getDB()
Return
* PDO return pdo object

### static Model::getSchema();
Return
* Array information schema, auto increment field, relations

### static Model::transaction() and Model::commit()
Description
* Start tansaction
* Commit transaction
* If there will be problem transaction will be rolled back autommatically

Return 
* commit result or false if problem found

Usage
    
    $driver = new Drivers;
    $driver -> name = 'John';
    $driver -> last_name = 'Smith';
    $car = new Cars;
    $car -> name = 'Aton Martin';
    $car -> color = 'black';

    Model::transaction();
    $driver -> save();
    $car -> driver_id = $driver->driver_id;
    $car->save();
    Model::commit();

