##Welcome to the WPExpress wiki!

Some how you managed to find this little library and you want to take it for a ride. I hope you like what you find out here. 

##Contents

1. [How to Install](https://github.com/Page-Carbajal/WPExpress/wiki#how-to-install)
2. [The Query class](https://github.com/Page-Carbajal/WPExpress/wiki/The-Query-Class)
    - [Custom Post Type Query](https://github.com/Page-Carbajal/WPExpress/wiki/The-Query-Class)
3. [The Post class](https://github.com/Page-Carbajal/WPExpress/wiki/The-Post-Class)
    - [Create a Custom Post](https://github.com/Page-Carbajal/WPExpress/wiki/The-Post-Class)
    - TODO: Deprecate this class. To be replaced with BaseCustomPostTypeClass
5. [The SettingsPage Class](https://github.com/Page-Carbajal/WPExpress/wiki/The-SettingPage-Class)
    - [Create a Settings Page](https://github.com/Page-Carbajal/WPExpress/wiki/The-SettingPage-Class)
    - ***Note***: This class will be renamed to BaseSettingsPage
6. [The Dashboard Widget](https://github.com/Page-Carbajal/WPExpress/wiki/The-DashboardWidget-Class)
    - [Create a Dashboard Widget](https://github.com/Page-Carbajal/WPExpress/wiki/The-DashboardWidget-Class)
7. The BaseAPI class
    - To Be Developed


##How to Install

Clone the repository to your **vendors** directory and add the following lines to your composer JSON

```javascript
    "require": {
        "page-carbajal/wpexpress": "dev-master"
    },
    "repositories": [
        {
            "type": "git",
            "url": "https://github.com/Page-Carbajal/WPExpress.git"
        }
    ],
```

CD to the root of your project and type `composer update; composer dump-autoload -o;` then hit enter. 

You are ready to use WPExpress

##Why another Abstraction Layer for WordPress?

**WordPress** is awesome. It powers 20% of the websites in the world and is probably the best known CMS. The community is huge and you can get support in a variety of places. 

I know a lot of naysayers will cite all of the platform faults and problems. We all know bad code exists. It exists in the core, in the plugins, in the themes. And this is in part because of the platform, because of the language, but it is mostly because there are not so many developer tools as there are user tools. 

This is a tool for developers. It allows you to add common functionality to your themes and plugins within your own code. This is not a plugin and is not intended to be used as one. There are many great plugins out there if what you want is a UI to run this tasks. 

WPExpress provides a set of Abstractions to help you get rid of the mundane and focus on the significant code.

- WPQuery abstraction
- Custom Post Type abstraction
- Settings Page abstraction
- Dashboard Widget Abstraction

The Query class will allow you to run queries in an ORM like fashion. No more worries about what the current loop is. 

The Custom Post Type abstraction will allow you to create CPTs and fields with ease. It manages validation and storage, and a handler to get the field values. 

The Settings Page abstraction will allow you to create a Settings Page and manage the data. 

The Dashboard Widget abstraction. Well you can guess. 

There's a lot of future in the language above because this project is currently under development. So stay tuned for updates.

WPExpress is made with love and dedication in Cancun, Mexico by [Page Carbajal](http://pagecarbajal.com)


