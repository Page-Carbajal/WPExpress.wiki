##WPExpress/Abstractions/SettingsPage

Once you have WPExpress in your codebase you can use the **SettingsPage** class to build your own settings page

```php
<?php
/**
 * Developer: Page Carbajal (https://github.com/Page-Carbajal)
 * Date: October 21 2015, 1:42 PM
 */

namespace MyNamespace;

use WPExpress\Abstractions\SettingsPage;

class MyOptions extends SettingsPage
{

    public function __construct()
    {
        parent::__construct( __('My Options', 'mytextdomain'), 'manage_options', 'my-options' );

        $description = __( 'A small description.', 'mytextdomain' );
        $this->addMyFields()
             ->setPageDescription($description)
             ->setPageTitle(__('Email Tool', 'mytextdomain'))
             ->registerPage('options');

    }

    public function addMyFields()
    {
        $atts = array( 'style' => 'min-width: 400px;', 'readonly' => false );
        $this->registerMetaField( 'idNumber', __( 'ID Number', 'mytextdomain' ), 'text', '', $atts );
        $this->registerMetaField( 'title', __( 'Title', 'mytextdomain' ), 'text', '', $atts );
    }

}

// On your Setup File
//// Register the Page
$options = new MyOptions();
//// Retrieve option values
$options->getValue('title');

```

https://codex.wordpress.org/Creating_Options_Pages#Example_.232

