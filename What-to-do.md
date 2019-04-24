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


# Using Layout files
In the folder views, you can create a layout file, say `layout.blade.php` in which you put the "skeleton" of your site, like a basic template in which you have a navbar, a footer, an header et similia.
But how to put in our layout what we need in a particular page?

Use `@yield('ContentName)`
so we can go back in about.blade.php file, delete all of the content equal to the one contained in our layout.blade.php file and write:
```php
@extends('layout')
```
For instance, if you have to extend a page inside an internal folder (folder wich **has to be** inside your `views` folder), you can write
```php
@extends('foldername.file')
```
or
```php
@extends('foldername/file')
```

Now we can write our section which will be put where we wrote `@yeld('ContentName')` in the layout file
```php
extends('layout')
@section('ContentName')
    <h1>This words will appear instead of the yeld!</h1>
@endsection
```

We can add also a "default" value after the 'contentname' like `@yield('title', 'My Site!')` which will be loaded if the `@section('title')` won't be found.

You can pass attributes in the @section directly inline, for example:
say we got our layout.blade.php like this:
```php
<title>@yield('title', 'DefaultName')</title>
```
going into our about.blade.php we simply write
```php
@extends('layout')
@section('title', 'About us')
```
It's a useful way to save space into our editor if we really don't have to create a block-section.

// episode 5