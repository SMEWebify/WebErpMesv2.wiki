## Installation Steps

### 1.  Apply changes to .env file:

> `APP_ENV=production`

> `APP_DEBUG=false`

### 2.  Make sure that you are optimizing Composer's class autoloader map (docs):

>  `composer dump-autoload --optimize`

> or along install: `composer install --optimize-autoloader --no-dev`

> or during update: `composer update --optimize-autoloader`

### 3.  Optimizing Configuration Loading:

> `php artisan config:cache`

### 4. Optimizing Route Loading

> `php artisan route:cache`

### 5. Compile all of the application's Blade templates:

> `php artisan view:cache`

### 6. Cache the framework bootstrap files:

> `php artisan optimize`

### 7. (Optional) Compiling assets ([docs](https://laravel.com/docs/master/mix#running-mix))

> `npm run production`

### 8. (Optional) Generate the encryption keys Laravel Passport needs ([docs](https://laravel.com/docs/master/passport#deploying-passport))

> `php artisan passport:keys`

### 9. (Optional) Start Laravel task scheduler by adding the following Cron entry ([docs](https://laravel.com/docs/master/scheduling#introduction))

> `* * * * * cd /path-to-your-project && php artisan schedule:run >> /dev/null 2>&1`

### 10. ((Optional) Install, config and start the Supervisor ([docs](https://laravel.com/docs/master/queues#supervisor-configuration))


### 11. ((Optional) Create a symbolic link from public/storage to storage/app/public ([docs](https://laravel.com/docs/master/filesystem#the-public-disk))

> `php artisan storage:link`

### 12. Run admin Seeder
> `
php artisan db:seed --class=PermissionTableSeeder`
> `
php artisan db:seed --class=CreateAdminUserSeeder`



***

### Laravel deployment [docs](https://laravel.com/docs/master/deployment)


***


[Source](https://stackoverflow.com/questions/59663762/laravel-what-steps-should-one-take-to-make-a-laravel-app-ready-for-production)