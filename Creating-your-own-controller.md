## Own controller?
As you know the tsFramework works with controllers to get the right response for a request to a specific URL or a URL pattern defined in **site/settings/routes.json**.

We know the **StaticPageController** with its **getPage** method which is the simplest implementation you can do.

Now you want to have more complex logic done by the controller than only put out a HTML template file. So you have to create your own controller and link it in a rout entry under **controller**. That's what we'll do on this site.