I just finished an upgrade to the WPExpress/UI project.

To make my coding experience more enjoyable, I created a class called **FieldCollection** a dictionary of sorts. This class stores all of my field definitions and renders them on demand. 

1. [Basic Settings Page](1-the-basic-settings-page)
2. [Custom Template Path](2-custom-template-path)

###1. Basic Settings Page

```php
class ThemeOptions extends BaseSettingsPage
{

    public function __construct()
    {
        parent::__construct('Theme Settings', 'manage_options');
        $this->setPageDescription('Built with WPExpress');
        $this->addPageOptions();
    }

    private function addPageOptions()
    {
        // Add a select field
        $mySelectValue = $this->getOptionValue('my-select');
        $this->fields->addSelect('my-select',array('Uno', 'Dos', 'Tres'))->setValue($mySelectValue)->addLabel('Select one');

        // Add select field
        $advancedList = array(
            array( "value" => '1', "text" => "One" ),
            array( "value" => '2', "text" => "Two" ),
            array( "value" => '3', "text" => "Three"),
            array( "value" => '4', "text" => "Four" ),
        );

        $advancedValue = $this->getOptionValue('my-advanced-select');
        $this->fields->addSelect('my-advanced-select', $advancedList)->addLabel('Advance Selection Yoooo!')->setValue($advancedValue);

        // Add a text area
        $mytextValue = $this->getOptionValue('my-text');
        $this->fields->addTextArea('my-text')->setID('something')->setValue($mytextValue);
        $this->fields->addLabel('My Text!')->setAttributes([ "rows" => 10, "cols" => 40 ]);

        return $this;
    }

    public function demo()
    {
        // Add a text Field
        $this->fields->addTextInput('my-text')->setAttribute('placeholder', 'Change This!')->setID('my-text-1');
        $this->fields->setValue( $this->getOptionValue('my-text') );
        // Add a Select Field
        $mySelectValue = $this->getOptionValue('simple-list');
        $simpleList   = array( "Item 1", "Item 2", "Item 3" ); // The options for the select field
        $this->fields->addSelect('simple-list', $simpleList)->setValue($mySelectValue);
        // Add a TextArea
        $myBigTextValue = $this->getOptionValue('my-big-text');
        $this->fields->addTextArea('my-big-text')->setValue($myBigTextValue)->setAttributes([ "rows" => '10', 'cols' => 40 ])->addLabel('My Big Text!');
    }
}
```

**So what changed?**

The fields object of course. Adding options to your page is really easy. Just call the methods **addTextArea**, **addTextInput**, **addHiddenInput**, **adSelect**, **addCheckBox** or **addRadioButton**. 

Set the attributes for the HTML output like this 

```php 

$this->fields('my-text')->setAttribute('placeholder', 'Some message!');
// Or a bunch of them at once
$this->fields('my-text')->setAttributes( [ 'readonly' => 'readonly', 'placeholder' => 'Some Message Here!', 'data-post-id' => 12345 ] );

```

###2. Custom Template Path

**Being Developed!**


Creating a Settings Page is today easier than it was before, so much that it makes me feel like I am cheating.