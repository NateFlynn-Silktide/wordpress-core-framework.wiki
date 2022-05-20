# Overview

The WordPress Core Framework comes with a utility class for generating Object Oriented themes quickly and easily.

To make use of this class, a theme simply needs to extend the `Theme` class found in the Core Framework. This can be achieved via a `use` statement at the top of your `functions.php` file to include the `\NateFlynn\Core\Classes\Theme` class.

> **functions.php**
```php

<?php

use \NateFlynn\Core\Classes\Theme;

final class MyCustomTheme extends Theme {

    // Your code goes here...

}

$theme = new Theme( $config );

```

If you want to create a generic `Theme` class for your own project, you can utilise PHP's `use as` syntax to alias the `Theme` class like so:

> **functions.php**
```php

<?php

use \NateFlynn\Core\Classes\Theme as BaseTheme;

final class Theme extends BaseTheme {

    // Your code goes here...

}

$theme = new Theme( $config );

```

For additional safety, you can also make your Theme class a single-instance (Singleton) class, by having it utilise the `SingletonTrait` trait  provided by the framework:

> **functions.php**
```php

<?php

use \NateFlynn\Core\Classes\Theme as BaseTheme;
use \NateFlynn\Core\Traits\SingletonTrait;

final class Theme extends BaseTheme {

    use SingletonTrait;

    // Your code goes here...

}

Theme::Instance( $config );

```

## Configuring your theme

In order to load anything useful, your theme needs to be supplied with a configuration object. This can be provided directly to the class instance by typecasting an array of options into an object and passing it to the class constructor like so:

> **functions.php**
```php

<?php

$config = (object) [
    "menus" => [
        "menu-slug" => __( 'Menu title' )
    ]
];

Theme::Instance( $config );

```

Alternatively (and recommended), you can assign all of your theme's configuration in a JSON config file and load it into your `functions.php` file using the `get_config` utility function:

> **config.json**
```json

{
    "menus": {
        "menu-slug": "Menu title"
    }
}

```

> **functions.php**
```php
<?php 

use function \NateFlynn\Core\get_config;

$config = get_config( dirname( __FILE__ ) );

Theme::Instance( $config );

```