##Create a WordPress Custom Post Type with WPExpress

To create a new WordPress **Post Type** in WPExpress we need to use 2 classes. Model/BaseModel and Model/BaseModelInterface.

**BaseModel** is our base class. It contains methods that will make you love working with your **custom post type** objects.

###Custom Post Type Declaration
```php
<?php

namespace SomeProject\Model;

use WPExpress\Model\BaseModel;

class Book extends BaseModel
{

}

```


Congratulations that is essentially the only code you need to create a Custom Post Type. Now, to be able to use it. You need to call the constructor at least one time when your theme or plugin starts.

To do this, just declare a filter like this one inside your **functions.php** file, or anywhere you see fit. 

```php 
function myCustomPostTypeRegistrationFunction()
{
    new SomeProject\Model\Book(null);
}
add_action( 'after_setup_theme', 'myCustomPostTypeRegistrationFunction' );
```

Remember to include the path to the class if you are not using **composer**. 