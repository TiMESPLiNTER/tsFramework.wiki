There is a very fast and flexible template engine inside this little framework. It works with custom tags. So you can extend the template engine like you want to.

The reason why this template engine is that fast is because the given html template file will be "compiled" to a normal PHP file which will be included afterwards (as long as there are no changes) and feeded with the data you provide.

## Basic usage

The usage of this template engine is very easy.

### Example
```php
<?php

$tplVars = array(
	'siteTitle' => 'Hello world',
	'intro' => 'This is a intro text to show how the template engine works!'
);

// Create the template cache object
$tplCache = new TemplateCache('path/to/cache/dir/', 'templates.cache');

// Instantiate template engine with cache object and namespace for custom tags (tst)
$tplEgnine = new TemplateEngine($tplCache, 'tst');

// Render html template with $tplVars
echo $tplEngine->render('/path/to/a/samplefile.html', $tplVars);

/* EOF */
```

### Selectors
You can select data stored in the template engine 

## Default custom tags
Some default custom tags are provided within the template engine. A documentation about them follows here.

### OptionsTag
**Description**
```html
<tst:options options="your_options" [selected="your_selections"] />
```

**Parameters**
* __options__: A key-value pair array.
```php 
$myOptions = array(0 => 'please choose colors', 1 => 'red', 2 => 'blue', 3 => 'green');
```
* __selected__: An array with selected values
```php 
$mySelection = array(1, 3);
```