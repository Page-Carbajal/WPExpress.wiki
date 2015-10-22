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
use WPExpress\UI\HTML\Tags;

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

***Revision 1***