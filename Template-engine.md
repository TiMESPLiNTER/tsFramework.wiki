There is a very fast and flexible template engine inside this little framework. It works with custom tags. So you can extend the template engine like you want to.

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