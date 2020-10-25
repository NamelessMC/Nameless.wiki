Greetings developer!

This guide assumes intermediate PHP knowledge. If you do not know PHP and want to make NamelessMC modules, we highly recommend you learn the basics first.

All modules require at least one file to work, named `init.php`. 
This file must be placed in `modules/<your module name>/init.php`.
Each time a page loads, NamelessMC will detect this file and execute the code inside of it automatically.
It is recommended to separate your `init.php` file and your module's main class, most people make the main class in a file called `module.php`.


In your `init.php` file, you must create a new instance of your module's main class, which ***must*** extend the `Module` class.
For example:
```php
<?php
// Demo module by Aberdeener
// init.php file

require_once ROOT_PATH . '/modules/DemoModule/module.php';
$module = new Demo_Module($language, $pages, $user, $queries, $navigation, $cache, $endpoints);
```
```php
<?php
// Demo module by Aberdeener
// module.php file

class Demo_Module extends Module {

    public function __construct($language, $pages, $user, $queries, $navigation, $cache, $endpoints) {
        $name = 'Demo Module';
	$author = 'Aberdeener';
	$module_version = '0.1.0-alpha1';
	$nameless_version = '2.0.0-pr8';

	parent::__construct($this, $name, $author, $module_version, $nameless_version);
    }

    public function onInstall() {
    }

    public function onUninstall() {
    }

    public function onEnable() {
    }

    public function onDisable() {
    }

    public onPageLoad($user, $pages, $cache, $smarty, $navs, $widgets, $template) {
    }

}
```
You will notice that when your module's main class extends the `Module` class, it is required to have some functions in it.
These functions are as follow:
- `onInstall();`
- `onUninstall();` (Not used yet:tm:)
- `onEnable();`
- `onDisable();`
- `onPageLoad();`

Their names are fairly understandable, they will each be called when that action happens.
Obviously, most of your module's core code will be in the `onPageLoad();` function, as that is called *every* time a page is loaded.

In your module's constructor, this is where you will want to:
- Initiate your module's information variables (name, author, version, etc)
- Add your pages to NamelessMC's page system
- Set your module's required variables which are **not** provided in the `onPageLoad();` function (Endpoints, Queries, etc)

In the `onPageLoad();` function, you will want to:
- Add your permissions to NamelessMC's permission system
- Add a sitemap method
- Add your pages to the navigation bars
- Initiate your module's widgets
- Initiate your module's API endpoints
- Add your module's hooks to NamelessMC's hook system

Let's dive into some more detail of your modules constructor.
- There are no required parameters.
- It must construct the parent `Module` class, and pass itself
