##WPExpress/Abstractions/SettingsPage

Once you have WPExpress in your codebase you can use the **SettingsPage** class to build your own settings page

```php
<?php
/**
 * Developer: Page Carbajal (https://github.com/Page-Carbajal)
 * Date: Octubre 21 2015, 1:42 PM
 */

namespace MyNamesPaceHere;

use WPExpress\Abstractions\SettingsPage;

class OptionsPage extends SettingsPage
{

    public function __construct()
    {
        // Invoke the paren constructor
        parent::__construct( 'My Page Title', 'manage_options' );
        $this->registerPage()->registerCustomFields();
    }


    private function registerCustomFields()
    {
        // API URL
        $this->addOptionField(
            Tags::textField('apiEndPoint',
                array(
                    'class' => 'form-control',
                    'value' => 'http://mysite.com/endpoint',
                    'labelText' => 'API URL'
                ) ) );

        // API Key
        $this->addOptionField(
            Tags::textField('apiSecretKey',
                array(
                    'class' => 'form-control',
                    'value' => '##$212238889SRTH!*%%BDF$@',
                    'labelText' => 'API Key'
                ) ) );

        return $this;
    }

}
```

**Note**Rather than creating new examples, I will try to compare our code to the WordPress codex. So You can see for yourself it this library makes sense. 

https://codex.wordpress.org/Creating_Options_Pages

***Revision 2***