##WPExpress/Model/BaseModel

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


##Documentation for version 0.6

```php
final class Service extends Post    
{

    public function __construct($bean = null)
    {
        parent::__construct($bean);
        // _x, __ and _e are WordPress specific translation functions.
        $this->postType = 'service';
        $this->postSlug = sanitize_title( _x( 'service' ,'Service Slug Declaration', 'my-text-domain') ); // Uses postType value by default
  
//        TODO: Develop addFieldMethod      
//        $this->addField( 
//            'name' => __('schedules', 'textdomain'), 
//            'label' => __('Schedules', 'textdomain'), 
//            'type' => 'textarea',
//            'placeHolder' => '8:00, 9:00, 10:00',
//            'transform' => 'listFromCSV' );            
    }
}

// Usage
add_filter('init', 'myInitHook');

function myInitHook(){
    new Service();
}

// Prebuilt Basic CRUD and Traversing

function someOtherFunction(){

    $allServices = Service::getAll();
    foreach( $allServices as $service){
        // TODO: Do something pretty
        $service->getField('price')->format('currency');
    }
    
    $someServices = Service::getByField('price', 200); // All services that have a price of 200
    $someServices = Service::getByTaxonomy('taxonomy', 'term'); // Get all services of the given Taxonomy

    // Get one service by ID
    $oneService = new Service($id);
    // Default methods
    $oneService->getThumbnail();
    $oneService->getThumbnailURL();
    $oneService->getContent(); 
    $oneService->getTitle();
    $oneService->getField('schedules'); // Or $oneService->schedules

    // TODO: Develop Update a field and Save
    $oneService->set('price', 300)->save();
    // TODO: Develop  Delete
    $oneService()->delete() // TBD
    // TODO: Develop Create a new Service
    $newService = new Service();
    $newService->set('price', 300);
    $newService->set('post_title', 'New Service');
    $newService->save(); // TBD   
}
```