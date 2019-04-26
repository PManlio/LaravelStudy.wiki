# Controllers
If you're in a situation in which your web.php page is like this:
```php
Route::get('/', function () {
    return view('welcome', [
        'foo' => 'bar'
    ]);
});
Route::get('/shop', function () {
    return view('shop');
});
Route::get('/about', function () {
    return view('about');
});
Route::get('/contact', function () {
    return view('contact');
});
... and sooo on
```
maaaybe your code could be a little bit unconfortable to read.

However, for this Laravel got us `controllers`.
So, when i got the homepage, instead running a function that returns me a view, i can launch  a `'PagesController'`
##### I could create this file manually, going in the folder myfirstsite/app/Http/Controllers and create my file PagesController.php, but...
#### Laravel offers a way to create it automatically.
going in the terminal, if we type `$ php artisan` we'll get a list containing a huge ammount of commands. We need to **make** a new file, so simply we can write

`$ php artisan make:controller PagesController`

And Laravel will make the magic for us.

Now, going in /app/Http/Controllers we'll find what we wanted: `PagesController.php`.

Inside of that file, we'll find this code:
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class PagesController extends Controller
{
    
}
```

Basically we have to create a function that returns a view, so we take this code:
```php
Route::get('/', function () {
    return view('welcome', [
        'foo' => 'bar'
    ]);
});
```
and we put it inside our controller:
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class PagesController extends Controller
{
    public function home() {
        return view('welcome')->withFoo('bar');
    }
}
```
while in the web.php file we write only:
```php
Route::get('/','PagesController@home');

Route::get('/shop', function () {
    return view('shop');
});
Route::get('/about', function () {
    ...
```
So let's write everything inside the controller we created:

In `PagesController.php` we write:
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class PagesController extends Controller
{
    public function home() {
        return view('welcome')->withFoo('bar');
    }
    
    public function shop() {
        return view('shop');
    }

    public function about() {
        return view('about');
    }

    public function contact() {
        return view('contact');
    }
}
```
while in `web.php` we'll simply write:
```php
Route::get('/', 'PagesController@home');
Route::get('/shop', 'PagesController@shop');
Route::get('/about', 'PagesController@about');
Route::get('/contact', 'PagesController@contact');
...
```
So, basically, with **'Controller@methodName'** you call the method `methodName()` contained in the `class Controller` inside `Controller.php`.
