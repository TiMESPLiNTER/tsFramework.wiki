# Basic usage
It's very easy to start with the tsFramework. Let's do it together.

## How the framework works
A request to the framework will be treated like that:

1. Client requests an URL for e.x. **tsfw.localhost/home**
2. Server takes the request and guide it to the **tsfw_src/framework.php**, here begins the magic
3. The framework looks up a route in the file **site/settings/routes.json** that matches the URI **/home**
4. tsFramework invokes the controller given for the route and gets the response from it
5. It sends the response to the client

That's already everything you have to know about it.

## How to create a static page
Okay now we want to create our first static page accessable under the route **/basic-usage**. For that we do the following:

<ol class="feature-list">
    <li>
        <h4>Create a route entry</h4>
        <p>Open the file <i>site/settings/routes.json</i> in your favourite editor.</p>
        <p>Insert at the end of the file the following code:</p>
        <code>"basic-usage": {
    "pattern": "/basic-usage",
    "controller": "ch:timesplinter:controller:StaticPageController:getPage",
    "method": "GET"
}</code>
        <p>You have to separate the new entry with a comma (,) from the entry before. The <i>StaticPageController:getPage</i> does only look up in the dir <i>site/temapltes/default/pages</i> if a file with the key of the route exists, renders it and sends it as response.</p>
    </li>
    <li>
        <h4>Create the HTML file</h4>
        <p>Now we've to create the file in the path <i>site/temapltes/default/pages</i> and fill it with some content. For e.x. as follows:</p>
        <code>&lt;h1>It works&lt;/h1>
&lt;p>hello world&lt;/p></code>
    </li>
    <li>
        <h4>Et voilà!</h4>
        <p>That's all. Call the URL <i>tsfw.localhost/basic-usage</i> and it should work. The tsFramework will do the whole bunch of other stuff for you.</p>
        <p>If you like to know more about the framework and how to work with it please visit the <a href="/advanced">Advanced</a> site.</p>
    </li>
</ol>