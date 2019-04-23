This guide suppose you already downloaded and installed Laravel and all of its requirements.

## Select directory in which you want to create your Laravel website.

Then go

`$ laravel new myfirstsite`

After you do that you can open myfirstsite folder with your code editor (Atom/VSCode...)

Switch inside the myfirstsite folder via `$ cd myfirstsite`

`$ php artisan serve` is used to "run" your site. Infact without this command you wont be able to see your website. It is a sort of localhost.

###### if you don't find artisan, go use `composer update`

## First steps inside folders.
Into the routes folder ther are a few files.

In particular, web.php contains your main routes, like:

```php
Route::get('/', function () {
    return view('welcome');
});
```
Which basicalli means: in our `route` (aka link), when we `get` the page called -in this case- `/`, we `return` a view called `welcome`.

This means that the framework knows that when we ask to return a view, it has to check in the myfirstsite/resources/view folder if there's a file `.blade.php` which has that name. By default we have the page welcome.blade.php


By creating a new file .blade.php, like, say `about.blade.php` you can get it in your website by adding in web.php this code:
```php
Route::get('/about', function () {
    return view('about');
});
```
###### it is obvious that in the main page you gotta write a `<a href='/about'></a>` sort of link, but i guess you're smart enogh :D 

To be continued
```php
// episodio 4: https://laracasts.com/series/laravel-from-scratch-2018/episodes/4
```