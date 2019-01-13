It's also very simple let say we hav class 

**Car** - we want the Car have few Tires and one Driver (as example on introduction page)

tables in db 

`car_id|driver_id|speed`**moto_cars**

`tire_id|car_id|state`**moto_tires**

`driver_id|name|last_name`**moto_drivers**


Lets get connected - the is prefix "moto_" in table names
`

    Model::_setDB(
    
        array(
   
            'host' => 'localhost',

            'name' => 'moto',

            'user' => 'moto_user',

            'pass' => 'motoStrongPass426!',

            'charset' => 'utf8',

            'prefix' => 'moto_',

        )

    );

`

We will have 3 classes:

`class Cars extends Model {}`

`class Tires extends Model {}`

`class Drivers extends Model {}`

To set relation we will use methods **initialize()** and **hasOne()** or **hasMany()** let's start with Car

`    

    class Cars extends Model
    {
        public function initialize()
        {
            // hasMany and hasOne need two or three params
            // first is field from cars
            // second is related model name
            // third is field of related model - if it's the same as car field we don't need it
            $this->hasMany('car_id', 'Tires', /* optional */ 'car_id' );
            $this->hasOne('driver_id', 'Drivers');
        }

    }

    class Tires extends Model{}
    class Drivers extends Model{}

`




