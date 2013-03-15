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

In this class you can now overwrite the hook functions. These are the followings:

* beforeRequestBuilt()
* afterRequestBuilt()
* beforeResponseBuilt()
* afterResponseBuilt()
* beforeResponseSent()
* afterResponseSent()

On each functions you can access the `Core`object with `$this->core`.