## Own controller?
As you know the tsFramework works with controllers to get the right response for a request to a specific URL or a URL pattern defined in **site/settings/routes.json**.

We know the **StaticPageController** with its **getPage** method which is the simplest implementation you can do.

Now you want to have more complex logic done by the controller than only put out a HTML template file or extend the functionality of the **StaticPageController**. So you have to create your own controller and link it in one or more route entry or entries under **controller**. That's what we'll do on this site.

## How to start?
The tsFramework gives you an abtsract class `FrameworkController` which gives you the constructor you need for you controller. So if you want to build your own controller for your web application you have to extend it with the basic `FrameworkController` class. This looks like that:

```php
<?php

namespace \ch\myapp\controller;

use ch\timesplinter\controller\FrameworkController;

class MyController extends FrameworkController {
	public function __construct(Core $core, HttpRequest $httpRequest, Route $route) {
		parent::__construct($core, $httpRequest, $route);
	}
}

/* EOF */
```

That's already everything you have to do for creating your own controller. But you can't use it to route an URI to that controller because you must have at least one method which returns a `HttpResponse` object. In this object all the response related information is stored (the HTTP return code, headers and of course the response content). So if we implement such a method our controller looks like that:

```php
<?php

namespace \ch\myapp\controller;

use ch\timesplinter\controller\FrameworkController;
use ch\timesplinter\core\HttpResponse;

class MyController extends FrameworkController {
	public function __construct(Core $core, HttpRequest $httpRequest, Route $route) {
		parent::__construct($core, $httpRequest, $route);
	}
	
	/**
	 * Puts out "My first response"
	 * @return HttpResponse
	 */
	public function samleResponse() {
		$html = '<!doctype html><html><head><title>Sample response</title></head><body>My first response</body></html>';
		
		$headers = array(
			 'Content-Type' => 'text/html; charset=UTF-8'
			,'Content-Language' => $this->core->getLocaleHandler()->getLanguage()
		);
		
		return new HttpResponse(200, $html, $headers);
	}
}

/* EOF */
```