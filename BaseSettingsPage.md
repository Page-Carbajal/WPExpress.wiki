##Class WPExpress\Admin\BaseSettingsPage

The BaseSettingsPage class is an abstract class you can extend to create your own custom Settings Pages in WordPress.

##Public Methods

1. The constructor
2. setTopParentMenu
3. registerPage
4. addMenuItem
5. setPageTitle
6. setPageDescription
7. setCustomTemplatePath
8. useMustacheTemplates
9. useTwigTemplates
10. [fields object](#10-fields-object)
11. [fields method](#11-fields-method)
12. [getOptionValue](#12-getoptionvalue-method)
13. [render](#13-render-method)

###10. fields object

The Fields Object is a [WPExpress/UI/FieldCollection](https://github.com/Page-Carbajal/WPExpress-UI/wiki/FieldCollection) object. 

Use this object to add your options to the Settings Page

**Example**

```php
<?php 

use WPExpress\Admin\BaseSettingsPage;

class MyPage extends BaseSettingsPage
{
    public function __construct()
    {
        // Configuration code
        $this->addPageOptions();
    }

    private function addPageOptions()
    {
        // Add a text input
        $this->fields->addTextInput('my-text')->setID('something')->addLabel('My Text!')->setID('my-big-text');
        // Add a select field with a label 
        $this->fields->addSelect('my-select',array('Uno', 'Dos', 'Tres'))
        $this->fields->addLabel('My Spanish Numero');
        $this->fields->setID('spanish-numero');
        // Add a text area
        $this->fields->addTextArea('large-text')->setID('something')->addLabel('My Text!')->setID('my-big-text');

        // Change the id of the text input
        $this->fields('my-text')->setID('little-text');

        return $this;
    }
}
```

The **fields** object doesn't actually build any HTML, it is a dictionary of sorts. Storing all of the field data until it needs to be rendered. 

***Notice*** how **$fields** can invoke methods like **setID** and **setAttribute**. This is possible because by default it assigns the properties to the last created element. If you need to change a property on a previous field you would call the **[fields method](#fields-method)**. 

Visit the **[FieldCollection](https://github.com/Page-Carbajal/WPExpress-UI/wiki/FieldCollection)** page for more information. 

###11. fields method

This is a helper method to set the current field index and allow you to set properties to the object. 

**Example**

You have declared all of your options and now want to set a custom id attribute for the field **email**

```php

$this->fields('email')->setID('contact-us-email');

```

Visit the **[FieldCollection](https://github.com/Page-Carbajal/WPExpress-UI/wiki/FieldCollection)** page for more information. 

###12. getOptionValue method

This, is one of the most important methods on this class. 

Use this method to access any of your option values. 

```php
$options = new MyOptions(); //MyOptions is a class extending the BaseSettingsPage

echo $option->getOptionValue('my-theme-option');
echo $option->getOptionValue('my-theme-option-2');
```

###13. render method

This method returns the HTML output by calling WPExpress/UI/RenderEngine to render your **Settings Page**.

It gets hooked to a **WordPress** action on the addMenuItem class. 

https://codex.wordpress.org/Creating_Options_Pages#Example_.232