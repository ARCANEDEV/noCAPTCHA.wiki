# Installation and Setup

## INSTALLATION

### Composer
You can install this package via [Composer](http://getcomposer.org/) by running this command `composer require "arcanedev/no-captcha:~2.0"`.

Or by adding the package to your `composer.json` 

```json
{
    "require": {
        "arcanedev/no-captcha": "~2.0"
    }
}
```    

Then install it via `composer install` or `composer update`.

> For Laravel 4.2, use `~1.2` version.

### Laravel

#### Setup
Once the package is installed, you can register the service provider in `config/app.php` in the `providers` array:

```php
'providers' => [
    ...
    'Arcanedev\NoCaptcha\Laravel\ServiceProvider',
],
```

And the facade in the `aliases` array:

```php
'aliases' => [
    ...
    'Captcha' => 'Arcanedev\NoCaptcha\Laravel\Facade',
],
```

> For Laravel 4.2, the config file is located in `app/config/app.php`