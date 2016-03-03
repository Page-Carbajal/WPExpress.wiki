##WPExpress/Model/BaseModel

BaseModel is the class we need to extend to create our own **Custom Post Types**

```php

namespace SomeNameSpace;


use WPExpress\Model\BaseModel;


final class Book extends BaseModel
{

    public function __construct( $bean )
    {

        static::$postType   = 'book';
        $this->postTypeSlug = 'book'; // Set Yours for to register your CPT

        $post = null;
        if( is_int($bean) ) {
            $post = get_post($bean);
        } elseif( ( $bean instanceof \WP_Post ) && !empty( $bean->ID ) ) {
            $post = $bean;
        }

        if( !empty( $post ) ) {
            $this->post    = $post;
            $this->ID      = $post->ID;
            $this->title   = $post->post_title;
            $this->content = $post->post_content;
            $this->excerpt = $post->post_excerpt;
            // TODO: Load the rest of the significant properties
        }

    }

    /**
     * Override this function on your theme to set your Custom Post Type
     *
     * @return string. The custom post type.
     */
    public static function getPostType()
    {
        if( !isset( self::$postType ) ) {
            static::$postType = 'book';
        }
        return static::$postType;
    }

}


```


##Documentation for version 0.6

###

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