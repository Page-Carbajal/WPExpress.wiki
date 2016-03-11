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
    new SomeProject\Model\Book();
}
add_action( 'after_setup_theme', 'myCustomPostTypeRegistrationFunction' );
```

Remember to include the path to the class if you are not using **composer**. 

###Custom Fields

So far we have managed to create a new **Custom Post Type** but we need extra information for our **Book**. Information like ISBN, Price, Rating, Publication Year, Edition and so forth.

ISBNs are unique. There cannot be two or more books with the same ISBN. So we decide to make this a unique meta field. 

Authors are attention divas, and to keep up with their need-for-attention they tend to write more than one book. So instead of using a field, we will be using a Taxonomy for the Author. 

The rest of the information will meta values as well.

```php 
<?php 

namespace MyPlugin\Model;

use WPExpress\Model\BaseModel;

class Book extends BaseModel
{
    public function __construct( $bean = null )
    {
        parent::__construct($bean);

        $this->registerCustomFields();
    }

    private function registerCustomFields()
    {
        $this->fields->addTextInput('ISBN')
            ->addTextInput('Price')
            ->addTextInput('Rating')
            ->addTextInput('Edition')
            ->addTextInput('Publisher')
            ->addTextInput('YearPublished');
    }
}

```

That's it. You need no more configuration.

