##Create a WordPress Custom Post Type with WPExpress

Before we begin. Lets talk about what is a **Custom Post Types**, why **WordPress** allows for these and what you need to create a **Custom Post Type**.

A **Custom Post Type** is a customized Data Type defined within WordPress to manage more specific information. The need comes to be after the inclussion of **Custom Fields** for Posts, which were very useful and also quickly became a real pain to use. 

WordPress provides you with 3 basic components for a **Custom Post Type** 

- Title
- Content and
- Featured Image

If you need extra information –Like fields for a the ISBN and Price of a Book–, you need to indicate this to WordPress. 

Now imagine you have more than 10 extra fields and some of them are not related between them. They you need to manage to arrange this Data in sets that make sense.

Enter **MetaBoxes**. A MetaBox in **WordPress** is a Box for **Custom Fields** –Within the DB they're called meta fields an stored in a table called **wp_postmeta**–. You use this boxes to manage the Data Sets of your **Custom Post Type**, to design its information architecture. Also to set permissions for users and other goodies. 

In this section, you are going to learn how to use **WPExpress** to build the following:

1. A Basic **Custom Post Type** with just Title, Content and Featured Image for fields.
2. A **Custom Post Type** with your own set of **Custom Fields**
3. How to group your **Custom Fields** in **MetaBoxes**

### 1. Create a Basic Custom Post Type

To create a **Custom Post Type in WordPress** with WPExpress we need to create a class to ***Extend*** Model\BaseModel.

**BaseModel** is our base class. It contains methods that will make you love working with your **custom post type** objects.

####Custom Post Type Declaration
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

###2. Create a Custom Post Type with Custom Fields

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

When you run this code, you will find that all the fields have been added to a MetaBox with the title **Book's Information**.

WPExpress will evaluate your Custom Post Type code and determine you did not create a metabox for the custom data. This doesn't mean you don't need it. It just means you decided to let WPExpress deal with it. This is another example of **Convention over Configuration** in the Framework. 


###3. Group your Custom Fields with MetaBoxes

Ok. You already have a **Custom Post Type** with **Custom Fields**, but that's not enough for you, is it?.

No you want the freedom to build your own information architecture. At least I assume you would. So, lets dive in. 
 

**TBD**
