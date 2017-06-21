Begin by installing the package through Composer. The best way to do this is through your terminal via Composer itself:

```
composer require caffeinated/shinobi
```

Once this operation is complete, simply add the service provider to your project's `config/app.php` file and run the provided migrations against your database.

Service Provider
----------------
```php
Caffeinated\Shinobi\ShinobiServiceProvider::class,
```

Facade
------
```php
'Shinobi' => Caffeinated\Shinobi\Facades\Shinobi::class,
```

Then open the Kernel.php file in app\Http\Kernel.php and add this to user it as middleware : 

Middleware
----------
Shinobi provides middleware that you may assign to specific routes in your application. To register, simply append the following middleware to your `app/Http/Kernel.php` file under the `$routeMiddleware` property.

```php
 'has.role' => \Caffeinated\Shinobi\Middleware\UserHasRole::class,
 'has.permission' => \Caffeinated\Shinobi\Middleware\UserHasPermission::class,
```

Migrations
----------
You'll need to run the provided migrations against your database. Publish the migration files using the `vendor:publish` Artisan command and run `migrate`:

```
php artisan vendor:publish --provider="Caffeinated\Shinobi\ShinobiServiceProvider"
php artisan migrate
```