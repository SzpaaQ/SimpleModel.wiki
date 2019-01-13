### INTRODUCTION

Model class is for making easier to get data from db without writing queries again and again. 

Every table has to have primary auto_increment field to make it work correctly

It's simple to use for example to get Car (class name: Car) with car_id 1 just run

`$car = Car::findFirst(1);`

Now when we have model loaded and we want to get related Tires (class name : Tires) class (**hasMany**)

`$tires = $car->Tires; // let's say have 4 tires in 4 rows it will be an array with Tires instances` 

We have a car so it would be great if we know the driver (**hasOne**)

`$driver = $car->Drivers; // one car has one driver so result of this will be Drivers instance`


### Check **Declare relation** page to see how it works