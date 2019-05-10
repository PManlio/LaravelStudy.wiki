This guide suppose you already downloaded and installed Laravel and all of its requirements.

## Select directory in which you want to create your Laravel website.

Then go

`$ laravel new myfirstsite`

After you do that you can open myfirstsite folder with your code editor (Atom/VSCode...)

Switch inside the myfirstsite folder via `$ cd myfirstsite`

`$ php artisan serve` is used to "run" your site. Infact without this command you wont be able to see your website. It is a sort of localhost.

##### if you don't find artisan, go use `composer update`
It may happen that `composer update` doesn't work. Assure you run `$ sudo apt-get install php-mbstring` and `$ sudo apt-get install phpunit`. Plus, go open `/etc/php/7.2/cli/php.ini` and set (aka: remove the comment to) mbstring (btw, it should work even without this last step). Then turn back to your laravel website directory and run again `composer update`. The Vendor folder should be created.
To see if it works, go try `php artisan serve`. You should get in return this message: `Laravel development server started: <http://127.0.0.1:8000>`

### Remember: inside your laravel website folder, there should be a file called `.env.example`: rename it as `.env`
### Then run `php artisan key:generate`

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

# Passing datas to views
Suppose you want to see some tasks in a page, say in the homepage.

Go in the routes folder and open `web.php`
```php
Route::get('/', function () {
    $tasks = [
        'go to the store',
        'go to the market',
        'go to work'
    ];
    
    return view('welcome', [
        'tasks' => $tasks
    ]);
});
```
So we created a variable `$tasks` and when we return the view `welcome` we will return that variable's content in the section in `welcome.blade.php` that will contain the name `tasks` in this way:
```php
@extends('layout')

@section('content')
<h1>My first website!</h1>

<ul>
    <?php foreach ($tasks as task) : ?>
        <li><?= $task; ?></li>
    <?php endforeach; ?>
</ul>
@endsection
```

This was the traditional php version of the code. Laravel give us a simpler syntax. Rewriting this last peace of code:
```php
@extends('layout')

@section('content')
<h1>My first website!</h1>

<ul>
    @foreach($tasks as $task)
        <li>{{ $task; }}</li>
    @endforeach
</ul>
@endsection
```

Last few information for this page, I swear.
In the routes/web.php file we can add as many information we want, following informations given before. Like
```php
Route::get('/', function () {
    $tasks = [
        'go to the store',
        'go to the market',
        'go to work',
        'go shopping'
    ];
    
    return view('welcome', [
        'tasks' => $tasks,
        'foo' => '<script>alert("foobar")</script>'
    ]);
});
```
to make us return a peace of javascript code where we claim `foo` in the .blade.php file.`{{ $foo; }}` won't work.Here's quite different.
in the `welcome.blade.php` our sintax for foo has to be different, otherwise in the foo section we'll have a pure echo of what we wrote after `'foo' =>`.
So, here's the adjustment to do in the welcome.blade.php:
```php
@extends('layout')

@section('content')
<h1>My first website!</h1>

{!! $foo; !!}

<ul>
    @foreach($tasks as $task)
        <li>{{ $task; }}</li>
    @endforeach
</ul>
@endsection
```



### In the welcome.php file you can write both this:
```php
Route::get('/', function () {
    $tasks = [
        'go to the store',
        'go to the market',
        'go to work',
        'go shopping'
    ];
    
    return view('welcome', [
        'tasks' => $tasks,
        'foo' => 'foo'
    ]);
});
```
or this:
```php
Route::get('/', function () {
    $tasks = [
        'go to the store',
        'go to the market',
        'go to work',
        'go shopping'
    ];

    return view('welcome')->withTasks($tasks)->withFoo('foo');
});
```
Laravel provides us this way to recall method in the welcome.blade.php.
The framework see what's after `with` and knows that Tasks will be called somewhere in the file .blade.php.
Inside of () Laravel's going to look what parameters you're passing.

Parameters can be passed directly inline, like this:
```php
Route::get('/', function () {
    return view('welcome')->withTasks([
        'go to the store',
        'go to the market',
        'go to work',
        'go shopping'
    ]);
});
```

Finally, you can pass even more parameters inline:
```php
Route::get('/', function () {
    return view('welcome')->with([
        'foo' => 'bar',
        'tasks' => [
            'go to the store',
            'go to the market',
            'go to work',
            'go shopping'
        ]
    ]);
});
```