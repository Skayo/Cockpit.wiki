This instruments replaces the inbuilt View class of Flight. It's super simple template system inspired by [Plates](https://platesphp.com/) and makes the process of creating views and templates a lot easier.  
Basically I smashed the [North Template System](https://github.com/northphp/template) and the Flight View class together and created a completely new template system out of them.  
> Note that this is not a template language, but a template system, which uses native PHP code inside of the templates and is a lot faster and more lightweight!

## Configuration
The following is a list of all the available configuration settings for this instrument:
* `cockpit.views.path` - Directory containing the view template files. (default: ./views)
* `cockpit.views.components_path` - Directory containing the view template files for [components](#Components). (default: ./views/components)
* `cockpit.views.extension` - View template file extension. (default: .php)

## Usage
The usage outside of the templates is pretty similar to the in-built View class of Flight.  
So `Flight::render(...)` renders a view, `Flight::view()->set('key', 'value')` sets a template variable and so on.  
The only things that changed are the `render` function, which doesn't take a third parameter anymore, and the new `addFunction` function, used to add custom functions accessible inside of the templates.

The usage inside of the templates is completely new and similar to the [Plates](https://platesphp.com/) syntax, except for the way sections/blocks work.

### Template Functions
Template functions in Plates are accessed using the `$this` pseudo-variable.
```html
<p>Hello, <?=$this->e($name)?></p>
```

If the called function couldn't be found inside the View class, it will redirected to `Flight::`.  
So for example if you're using the [I18n](I18n) Instrument, you can just call `$this->t('hello')` to get translation strings.

#### Custom functions
In addition to the functions included, it’s also possible to add custom one-off functions, which you can then use in your templates.

Registering functions:
```php
Flight::view()->addFunction('up', function ($t) {
    return strtoupper($t);
});
```
To use this function in a template, simply call it like any other function:
```php
<?=$this->up('Hello')?>
```
It can also be used in `batch()`:
```php
<?=$this->batch('Hello', 'escape|up')?>
```

#### Batch function calls
Sometimes you need to apply more than one function to a variable in your templates. This can become somewhat illegible. The `batch()` function helps by allowing you to apply multiple functions, including native PHP functions, to a variable at one time.

```html
<!-- Example without using batch -->
<p>Welcome <?=$this->e(strtoupper(strip_tags($name)))?></p>

<!-- Example using batch -->
<p>Welcome <?=$this->batch($name, 'strip_tags|strtoupper|escape')?></p>
```

> The `escape` function here is the custom escape method described below.

The batch functions works well for “piped” functions that accept one parameter, modify it, and then return it. It’s important to note that they execute functions left to right and will favour extension functions over native PHP functions if there are conflicts.

```html
<!-- Will output: JONAS -->
<?=$this->batch('Jonas', 'escape|strtolower|strtoupper')?>

<!-- Will output: jonas -->
<?=$this->batch('Jonas', 'escape|strtoupper|strtolower')?>
```

#### Escaping
The `e` method provides a shortcut to `htmlspecialchars` which sanitizes unsafe, user supplied input prior to outputting it as HTML.
> Unlike Plates, the View class doesn't have an `escape` method (only the shorthand `e`) and doesn't support batch function calls.

```html
<h1>Hello, <?=$this->e($name)?></h1>
```

### Nesting

Including another template into the current template is done using the `insert()` function:

```html
<?php $this->insert('partials/header') ?>

<p>Your content.</p>

<?php $this->insert('partials/footer') ?>
```

#### Alternative syntax
The `insert()` function automatically outputs the rendered template. If you prefer to manually output the response, use the `fetch()` function instead:

```php
<?=$this->fetch('partials/header')?>
```

#### Assign data
To assign data (variables) to a nested template, pass them as an array to the `insert()` or `fetch()` functions. This data will then be available as locally scoped variables within the nested template.

```html
<?php $this->insert('partials/header', ['name' => 'Jonathan']) ?>

<p>Your content.</p>

<?php $this->insert('partials/footer') ?>
```

### Layouts
The `layout()` function allows you to define a layout template that a template will implement. It’s like having separate header and footer templates in one file.

#### Define a layout
The `layout()` function can be called anywhere in a template, since the layout template is actually rendered second. Typically it’s placed at the top of the file.

```html
<?php $this->layout('template') ?>

<h1>User Profile</h1>
<p>Hello, <?=$this->e($name)?></p>
```

#### Assign data
To assign data (variables) to a layout template, pass them as an array to the `layout()` function. This data will then be available as locally scoped variables within the layout template.

```php
<?php $this->layout('template', ['title' => 'User Profile']) ?>
```

#### Accessing the content
To access the sections/blocks from the child view in a layout, use the `yield()` function or define a block


```html
<!doctype html>
<html>
  <head>
    <title><?php echo $this->escape($title) ?></title>
  </head>
  <body>
    <?php $this->block('content') ?>
        <p>This is the parent content</p>
    <?php $this->endblock() ?>

    <footer class="footer"><?php $this->yield('footer') ?></footer>
  </body>
</html>
```

You chould also use `$this->yield` for rendering the title from the child.

```html
<title><?php $this->yield('title') ?></title>
```

```php
<?php $this->block('title', 'Page title') ?>
```

The main different between `yield` and `block` is that it can't have parent content.

### Extending A Layout

```php
<?php $this->extend('layouts/app', ['title' => 'Page title']) ?>
<?php $this->block('content') ?>
    <?php $this->parent() ?>
    This is the child content
<?php $this->endblock();
```

### Components and Slots

Components and slots provide similar benefits to blocks and layouts. It may be easier to understand than blocks and layouts.

The default components directory in paths are `components`

```html+php
<div class="alert alert-danger">
    <?php echo $slot; ?>
</div>
```

```html+php
<?php $this->component('alert') ?>
    <strong>Whoops!</strong> Something went wrong!
<?php $this->endcomponent() ?>
```

The `$slot` variable will contain the content we wish to inject into the component. The component can take in more data by sending in a array of data to `$this->component` as a second argument.

```php
<?php $this->component('alert', ['title' => 'Test']) ?>
```

```html+php
<div class="alert alert-danger">
    <h2><?php echo $title; ?></h2>
    <?php echo $slot; ?>
</div>
```

### Rendering template

```php
use North\Template\Template;

$template = new Template([
  'paths' => 'path/to/templates',
]);

$template->render('index');
```

## Examples
```php
<?php
require 'flight/Flight.php';
require 'cockpit/Cockpit.php';

Cockpit::useInstruments(['view']);

Flight::route('/', function(){
	Flight::render('home');
});

Flight::start();
```