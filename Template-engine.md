There is a very fast and flexible template engine inside this little framework. It works with custom tags. So you can extend the template engine like you want to.

The reason why this template engine is that fast is because the given html template file will be "compiled" to a normal PHP file which will be included afterwards (as long as there are no changes) and feeded with the data you provide.

## Basic usage

The usage of this template engine is very easy.

**Example**

Your php file looks like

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

And your template file looks like that
```html
<!doctype html>
<html>
<head>
<title><tst:text value="siteTitle" /></title>
</head>
<body>
<h1><tst:text value="siteTitle" /></h1>
<p><tst:text value="intro" /></p>
</body>
</html>
```

## Selectors

### Simple selector
You can select data stored in the template engine with the array key (from example above: 'siteTitle', 'intro'): `<tst:text value="siteTitle" />`.

### Nested selector
If you store an object or an array in the template engine you can access properties/entries of theme direct in your html template file.

**Example**

In your php file with the template engine do

```php
<?php

// ...

$myObject = new stdClass();
$myObject->test = 'hello world';
$myObject->nested = new stdClass();
$myObject->nested->prop = 'sample';

$currentTime = new DateTime();

$myArray = array('color' => 'red', 'animal' => 'Tiger');

$tplVars = array('my_object' => $myObject, 'current_time' => $currentTime, 'my_array' => $myArray);

$templateEngine->render('/path/to/template.html', $tplVars);

// ...

/* EOF */
```

In your html template to access the values do
```html
<tst:text value="my_object.test" /> <!-- output: hello world -->
<tst:text value="my_object.nested.prop" /> <!-- output: sample -->

<tst:text value="current_time.timestamp" /> <!-- calls: $currentTime->getTimestamp(), output: 165576979 -->

<tst:text value="my_array.animal" /> <!-- output: Tiger -->
```

## Default custom tags
Some default custom tags are provided within the template engine. A documentation about them follows here.

### OptionsTag
**Description**
```html
<tst:options options="your_options" selected="your_selections" />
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

### TextTag
**Description**
```html
<tst:text value="your_text" />
```

**Parameters**
* __value__: A variable from the template engine.
```php 
$tplVars = array('a_var' => 'hello world');
```

### PrintTag
**Description**
```html
<tst:text var="a_var" />
```

**Parameters**
* __var__: A variable from the template engine.
```php 
$tplVars = array('a_var' => 'hello world');
```

### ForTag
**Description**
```html
<tst:for var="array" as="entry" [odd-even="var_odd_even" [first-last="var_first_last" [grab="3" [counter="var_counter"]]]]>
<!-- HTML inside the loop -->
</tst:for>
```

**Parameters**
* __var__: A variable from the template engine.
* __as__: The name how you can access an entry inside the loop
* __odd-even__: The name for holding `odd` or `even` to check parity inside the loop
* __first-last__: The name for holding `first` or `ladst` to check for first or last element inside the loop.
* __grab__: Define how many entries should be grabbed and molded to a new sub array of entries.

```php
<tst:for var="my_array" as="entry_set" grab="3">
	<div class="group-of-3">
	<tst:for var="entry_set" as="entry">
		<tst:print var="entry" />
	</tst:for>
	</div>
</tst:for>
```

* __counter__: Holds the current counter state.
