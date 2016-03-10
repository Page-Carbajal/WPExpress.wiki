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
10. fields
11. [getOptionValue](#getoptionvaluemethod)
12. [render](#rendermethod)

###getOptionValue method

This, is one of the most important methods on this class. 

Use this method to access any of your option values. 

```php
$options = new MyOptions(); //MyOptions is a class extending the BaseSettingsPage

echo $option->getOptionValue('my-theme-option');
echo $option->getOptionValue('my-theme-option-2');
```

###render method

This method returns the HTML output by calling WPExpress/UI/RenderEngine to render your **Settings Page**.

It gets hooked to a **WordPress** action on the addMenuItem class. 

https://codex.wordpress.org/Creating_Options_Pages#Example_.232