##Create a WordPress Custom Post Type with WPExpress

To create a new WordPress **Post Type** in WPExpress we need to use 2 classes. Model/BaseModel and Model/BaseModelInterface.

**BaseModel** is our base class. It contains methods that will make you love working with your **custom post type** objects.

###Custom Post Type Declaration
```php
namespace SomeName;


final class Book extends BaseModel implements BaseModelInterface
{
    public function __construct( $bean = null )
    {
        $this->setSupportedFeatures(true, true, true);

        parent::__construct($bean);
    }

    public static function getPostType()
    {
        if( !isset( self::$postType ) ) {
            static::$postType = 'book';
        }
        return static::$postType;
    }
}

```


Congratulations that is essentially the only code you need to create a Custom Post Type. Now, to be able to use it. You need to call the constructor at least one time when your theme or plugin starts.

To do this, just declare a filter like this one inside your **functions.php** file, or anywhere you see fit. 

```php 
function myCustomPostTypeRegistrationFunction()
{
    new SomeName\Book();
}
add_action( 'after_setup_theme', 'myCustomPostTypeRegistrationFunction' );
```

Remember to include the path to the class if you are not using **composer**. 
