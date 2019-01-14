### We can get related models with condition

For example limit 10, set ordering, find row with name like something group or pagination

General rule and usage will be the same as Model::find() function but actually we don't need to use it.

Instead of using Model::find() simply use **Model::get[Related_model_name]()**

Let's start with writing model and it's relation

    // Model Drivers. One driver may have many Cars
    class Drivers extends Model
    {
        public function initialize()
        {
            $this->hasMany('driver_id', 'Cars');
        }
    }
    // Model Cars
    class Cars extends Model {}

Now let's get some drivers

    $drivers = Drivers::find(
        array(
            'order' => 'age DESC', // get the oldest first
            'page' => 1,
            'perpage' => 10,
        )
    );

Now let's get max 5 cars ordered by name and name containing letter "c" for each driver

    foreach ($drivers as $driver) {
        $cars = $driver -> getCars(
            array(
                'name like :name',
                'order' => 'name asc',
                'bind' => array(
                    'name' => '%c%'
                ),
                'limit' => 5,
            )
        );
    }

### To get related model with parameters just use function **Model::get[Related Model Name]()** which will work as Model::find();

