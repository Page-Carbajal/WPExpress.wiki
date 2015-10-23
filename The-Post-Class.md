##WPExpress/Model/Post


###How to declare a Custom Post Type
```php
final class Service extends Post    
{

    public function __construct($bean){
    
        
        // Uses WordPress _x function to generate the translations. You can use __ instead
        $translatedPostType = _x( 'service' ,'Post Type Service Declaration', 'text-domain');
        $this->postType = sanitize_title( $translatedPostType );
        $this->postSlug = sanitize_title( _x( 'service' ,'Service Slug Declaration', 'text-domain') ); // Uses postType value by default
        
        $this->addField( 
            'name' => __('price', 'textdomain'), 
            'label' => __('Price', 'textdomain'), 
            'type' => 'number',
            'placeHolder' => '0.00');

        $this->addField( 
            'name' => __('schedules', 'textdomain'), 
            'label' => __('Schedules', 'textdomain'), 
            'type' => 'textarea',
            'placeHolder' => '8:00, 9:00, 10:00',
            'transform' => 'listFromCSV' );
            
        parent::__construct($bean);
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
    // Update a field and Save
    $oneService->set('price', 300)->save();
    // Delete
    $oneService()->delete()
    // Create a new Service
    $newService = new Service();
    $newService->set('price', 300);
    $newService->set('post_title', 'New Service');
    $newService->save();
    
}
```