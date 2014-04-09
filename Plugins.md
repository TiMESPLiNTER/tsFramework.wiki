Plugins are classes provided from either the tsFramework or 3th party people and can change the way the framework handles specific things. Plugins can hook in at some points of the framework flow and create or modify objects and much more.

## Let's create one
If you would like to create a plugin on your own, it's very easy. The framework provides you an abstract class `ch\timesplinter\core\FrameworkPlugin` with all the hooks you can use.

So your basic plugin class should look like:

```php
<?php

namespace ch\myapp\plugins;

use \ch\timesplinter\core\FrameworkPlugin;

class MyPlugin extends FrameworkPlugin {
	// override methods from FrameworkPlugin here
}

/* EOF */
```
In this class you can now overwrite the hook methods. These are the followings:

* beforeRequestBuilt()
* afterRequestBuilt()
* beforeResponseBuilt()
* afterResponseBuilt()
* beforeResponseSent()
* afterResponseSent()

On each method you can access the `Core` object with `$this->core` because the `FrameworkPlugin` class is holding a reference for you.

Place the plugin file in **ch\myapp\plugins** the framework will find it on its own if the plugin is activated. If you're done with the development of your plugin you can activate it by inserting the plugin class as a new entry into the **site/settings/plugins.json** file. That's all.

## Own plugin hooks
You can define your own hooks plugins can use for your module. To call your custom hook in your module add this line of code where the framework should invoke the hook for the loaded plugins:

```php
<?php

$param1 = 'hello world';
$param2 = 42;

$this->core->invokePluginHook('yourHookName', $param1, $param2);

/* EOF */
```

The two paramters are optional. You can invoke the hook with any number of parameters (even none). For this hook your plugin would look like:

```php
<?php

namespace ch\myapp\plugins;

use \ch\timesplinter\core\FrameworkPlugin;

class MyPlugin extends FrameworkPlugin {
	public function yourHookName($param1, $param2) {
		var_dump($param1, $param2);
	}
}

/* EOF */
```