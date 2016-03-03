##Welcome to the WPExpress wiki!

Some how you managed to find this little project and you want to take it for a ride. First of all thank you for your interest, I hope you like what you find here.. 

##Contents

0. [How to Install](https://github.com/Page-Carbajal/WPExpress/wiki#how-to-install)
1. **WPExpress/Query** Database Abstractions
    - [Query](https://github.com/Page-Carbajal/WPExpress/wiki/Query)
    - [Taxonomy](https://github.com/Page-Carbajal/WPExpress/wiki/Taxonomy)
    - [User](#)  **Under Development**
    - [UserRole](#)  **Under Development**
    - [Transient](#)  **Under Development**
2. **WPExpress/UI** Mustache and Twig Implementation
    - [RenderEngine](#) **No Docs :( **
    - [HTML/Tags](#) **No Docs :( **
3. **WPExpress** The Framework
    - [Post and Page](https://github.com/Page-Carbajal/WPExpress/wiki/The-Post-Class) ***Outdated documentation***
    - [Admin/BaseSettingsPage](https://github.com/Page-Carbajal/WPExpress/wiki/BaseSettingsPage) ***Outdated documentation***
    - [Admin/BaseMetaBox](#)  **Under Development**
    - [API/BaseAPI](#)  **Under Development**
    - [Model/BaseModel](https://github.com/Page-Carbajal/WPExpress/wiki/Model-BaseModel)
    - [Model/BaseTaxonomy](#) **No Docs :( **
    - [Model/BaseUser](#) **Under Development**
    - [Model/BaseUserRole](#) **Under Development**
4. Samples
    - [Create a Custom Post Type](https://github.com/Page-Carbajal/WPExpress/wiki/Samples---Create-Custom-Post-Type)
    - [Create a WordPress Settings Page](#) **Under Development**
    - [Create a Dashboard Widget](#) **Under Development**
    - [Using Mustache with WordPress](#) **Under Development**
    - [Using Twig with WordPress](#) **Under Development**
    - [Create a MetaBoxes for Custom Post Types](#) **Under Development**
    - [Create a WordPress API endpoint](#) **Under Development**
    - [Add Custom Fields to User Profile](#) **Under Development**
    - [Create Custom User Roles](#) **Under Development**


##How to Install

###Using composer

If you already have a composer enabled project just run this command from your terminal.

```bash
php composer.phar require page-carbajal/wpexpress
```

The previous command will download the latest version of [WPExpress](https://github.com/Page-Carbajal/WPExpress) to your vendor directory.

Remember to run the `composer dump-autoload -o` command to update your classmap.

You are ready to use **WPExpress**

##Why another WordPress Framework?

**WordPress** is awesome. It powers 20% of the websites in the world and is probably the best known CMS. The community is huge and you can get support in a variety of places. 

I know a lot of naysayers will cite all of the platform faults and problems. We all know bad code exists. It exists in the core, in the plugins, in the themes. And this is in part because of the platform, because of the language, but it is mostly because there are not many developer tools available.

**This is a tool for developers**

WPExpress allows you to add common functionality to your themes and plugins within your own code. This project is not a plugin and is not intended to be used as one. 

There are many great plugins and Frameworks out there if what you want is a UI to run customisation tasks.

**WPExpress** provides a set of Abstractions to help you get rid of the repetitive code and focus on the significant code.

I have learned a lot from several open source projects like [Symfony](https://github.com/symfony/symfony), [Laravel](https://github.com/laravel/laravel), [Grails](https://github.com/grails), [Mustache](https://github.com/bobthecow/mustache.php) and many more.

This Frameworks and tools allow me to develop beautiful code faster. They help use separate concerns, and create maintainable code. 

###WPExpress is a subset of components

- [WPExpress/Query](https://github.com/Page-Carbajal/WPExpress-Query)

    WPExpress Query is an abstraction of WP_Query and Taxonomy to simplify the CRUD and search operations of Posts, Pages, Custom Post Types and Taxonomies

- [WPExpress/UI](https://github.com/Page-Carbajal/WPExpress-UI)

    WPExpress/UI makes it a breeze to implement moustache and twig templating engines into your projects. It also provides a small HTML tags class to build forms and fields

- [WPExpress](https://github.com/Page-Carbajal/WPExpress)

    Finally, the Framework itself. It is a project that will empower you to build Custom Post Types, Settings Pages, API Endpoints, Dashboard Widgets, Widgets and Custom Fields without getting in the way you like to code

Currently in the alpha of Version 1.0.0. 

**WPExpress - A WordPress Framework for Developers** is made with love and dedication in Cancun, Mexico by [Page Carbajal](http://pagecarbajal.com)