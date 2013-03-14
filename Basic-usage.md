It's very easy to start with the tsFramework. Let's do it together.

## How the framework works
A request to the framework will be treated like that:

1. Client requests an URL for e.x. **tsfw.localhost/home**
2. Server takes the request and guide it to the **tsfw_src/framework.php**, here begins the magic
3. The requested domain will be looked up by the tsFramework in the file **site/settings/domains.json** (in this e.x. **tsfw.localhost**)
4. The framework looks up a route in the file **site/settings/routes.json** that matches the URI **/home**
5. tsFramework invokes the controller given for the route and gets the response from it
6. It sends the response to the client

That's already everything you have to know about it.

## Setup your domain
The tsFramework can handle different domains with different settings. You can for e.x. load for a domain **example1.com** a different template then for domain **example2.com** or **subdomain.example.com**. So we'll have a look now where to handle which domains should be catched by the framework and how they should be treated.

This takes place in the settings file under **site/settings/domains.json**. This looks alike:

```json
{
	"defaultDomain": "tsfw.example.com",
	
	"domains": {
		"tsfw.timesplinter.ch": {
			"localization": "browser",
			"timezone": "Europe/Zurich",
			"environment": "live",
			"template": "default",
			"startroute": "/home"
		},
		
		"tsfw.localhost": {
			"localization": "en_US",
			"timezone": "Europe/Zurich",
			"environment": "dev",
			"template": "default",
			"startroute": "/home"
		}
	}
}
```

The `defaultdomain` defines where requests to domains not specified should be redirected. In this case to `tsfw.example.com`.

The entries in `domains` specify the domains handled by the framework and with which options. You can define the template for your domain with `template`, the default route (start page) with `startroute`, the `environemnt` with the options `live` and `dev` (for development). `timezone` and the `localization`.

If the localization contains the value `browser`. The framework tries to detect the localization from the visitors browser.

Add your domain in this file and specify the options you want for it.

## How to create a static page
Okay now we want to create our first static page accessable under the route **/basic-usage**. For that we do the following:

### 1. Create a route entry

Open the file **site/settings/routes.json** in your favourite editor.
Insert at the end of the file the following code:

```json
"basic-usage": {
    "pattern": "/basic-usage",
    "controller": "ch:timesplinter:controller:StaticPageController:getPage",
    "method": "GET"
}
```

You have to separate the new entry with a comma (,) from the entry before. The **StaticPageController:getPage** does only look up in the dir **site/temapltes/{template specified for the domain}/pages** if a file with the key of the route exists, renders it and sends it as response.

### 2. Create the HTML file
Now we've to create the file in the path **site/temapltes/default/pages** and fill it with some content. The filename has to be equal to the name / id of the route: **basic-usage**.html. For e.x. as follows:

```html
<h1>It works</h1>
<p>hello world</p>
```
### 3. Et voilà!
That's all. Call the URL **tsfw.localhost/basic-usage** and it should work. The tsFramework will do the whole bunch of other stuff for you.

If you like to know more about the framework and how to work with it please visit the <a href="/advanced">Advanced</a> site.