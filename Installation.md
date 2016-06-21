Begin by installing the package through Composer. The best way to do this is through your terminal via Composer itself:

```
composer require caffeinated/shinobi
```

Once this operation is complete, simply add the service provider to your project's `config/app.php` file and run the provided migrations against your database.

Service Provider
----------------
```php
'Caffeinated\Shinobi\ShinobiServiceProvider'
```

Facade
------
```php
'Shinobi' => Caffeinated\Shinobi\Facades\Shinobi::class,
```

config/auth.php (Laravel 5.2)
-----
```php
'model' => App\User::class,
```

Migrations
----------
You'll need to run the provided migrations against your database. Publish the migration files using the `vendor:publish` Artisan command and run `migrate`:

```
php artisan vendor:publish
php artisan migrate
```