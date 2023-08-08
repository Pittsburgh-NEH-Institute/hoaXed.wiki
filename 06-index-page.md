## Recap

In earlier lessons you wrote code to return a user-specified page, such as a list of titles. You’ll use those same methods in this lesson, but augment them with some new XML and XQuery/eXist-db features as you configure a default main page.

## Goals

Websites typically have a default page that loads when the user doesn’t ask for a specific page by name. The default page has a filename, like any other page, and it can be called with that name, but it doesn’t have to be. For example, if your app is going to be located at <http://localhost:8080/exist/apps/hoaXed/>, you already know how to obtain a list of article titles with <http://localhost:8080/exist/apps/hoaXed/titles>. The default main page that you create in this lesson will be called *index* (thus *modules/index.xql* and *views/index-to-html.xql*), and you’ll be able to access it at <http://localhost:8080/exist/apps/hoaXed/index>, but you’ll also be able to access it by default if all you ask for is <http://localhost:8080/exist/apps/hoaXed/> or <http://localhost:8080/exist/apps/hoaXed> (that is, with or without a trailing slash). (You can call your main page what ever you want, but *index* is a common choice.)

For some project the index page might use XQuery to extract and format information from data sources, just like any other page, but in this app the index page will be static, so that a request for it will return content that has already been written out in full, and it won’t need to extract anything from any of the TEI source files. You’re going to learn how to use [XInclude](https://www.w3.org/TR/xinclude-11/), an XML technology, to manage that static content.

## How the controller finds the main page

You may recall that *controller.xql* uses an `if/then/else` operation to distinguish and process three types of requests:

1. A request that doesn’t specify a resource,
1. A request that specifies a resource that does not contain a dot, and
1. A request that specifies a resource that does contain a dot. 

You used the second type, requests without a dot, when you wrote the code to process a request for <http://localhost:8080/exist/apps/hoaXed/titles>, which the controller rewrites to invoke XQuery that creates the model and view. You won’t normally request files with a dot—the third type—explicitly, but the *views/html-template.xql* file that you wrote in lesson 5 includes a couple of HTML `<img>` elements that use `@src` attributes to point to the files that contain the images to be inserted into the output. Those filenames contain dots (e.g., *icon.png* in `<img src="icon.png" width="35" style="margin-right:1em;"/>` has a *.png* filename extension), and the controller fetches those files directly, without any URL rewriting. Since you want to load your default main page when the request doesn’t specify a resource, you’ll now be dealing with the first type.

The relevant part of the controller begins by checking whether the URL specifies a resource:

```xquery
if ($exist:resource eq '') then
  <dispatch xmlns="http://exist.sourceforge.net/NS/exist">
    <redirect url="{concat($context, $exist:prefix, $exist:controller, '/index')}"/>
  </dispatch>
```

The variable `$exist:resource` is automatically predefined as the last part of the URL after the part that points to the controller location. The controller location for you app is the main app directory (*hoaXed*), which means that if the URL entered by the user is `<http://localhost:8080/exist/apps/hoaXed/titles>`, the value of `$exists:resource` is `titles`. If, though, the user enters `<http://localhost:8080/exist/apps/hoaXed/>` there is nothing after the part that points to the controller, that is, the value is the empty string, represented in the controller `if` test by single quotation marks with nothing between them. When that happens the controller uses the `<redirect>` instruction to rewrite the original URL by appending the string `/index` to the full path through the controller, as if the user had entered `<http://localhost:8080/exist/apps/hoaXed/index>`. The use of `<redirect>` (instead of `<forward>`) means that the rewritten value is then passed through the controller again, which processes it similarly to the way it processes a request for any other specific page. This is why the URLs `<http://localhost:8080/exist/apps/hoaXed/>` and `<http://localhost:8080/exist/apps/hoaXed/index>` behave identically. The `$exist:resource` variable ignores any slash before the resource identifier, which is why <http://localhost:8080/eXist/apps/hoaxed> (without the trailing slash) also redirects to the index page.

## Creating the model

Because the content of the main page in the app you’re creating is static, the distinction between the model and the view is less obvious than with pages like the list of titles. You want the list of titles to be created dynamically so that if you add new TEI-encoded articles to the data, their titles will show up automatically. For this app, though, the main page doesn’t need to be created dynamically because it won’t change. At the same time, the controller expects for every page, including the main page, to create a model and pass it through two transformations to produce a view. It would be possible to exempt the main page from being passed through the pipeline, but that would require some fussy adjustments to the controller, and a simpler alternative for this page is to create a dummy model and let the XQuery that creates the view insert the predefined content, which you’ll author directly in HTML. Accordingly, *modules/index.xql*, which creates the model, looks as follows:

```xquery
xquery version "3.1";
declare namespace m="http://www.obdurodon.org/model";
<m:index>
Site landing page
</m:index>
```

The controller needs to pass well-formed XML in the model namespace into *views/index-to-html.xql*, but the content of that XML doesn’t matter because you aren’t going to use it. Among other things, this means that the phrase “Site landing page” is arbitrary, and you can replace it with any content. It will not appear on your site landing page, though, so only add placeholder text here.

## Creating the view

The controller passes the model through *views/index-to-html.xql* and then through *views/html-template.xql*, similarly to the way it processes any request in the app. For this page, though, *views/index-to-html.xql* doesn’t transform the model (which has no meaningful content); what it does instead is ignore the model entirely and just import the pre-existing HTML. The *views/index-to-html.xql* resource that does that looks like:

```xquery
xquery version "3.1";
declare namespace html="http://www.w3.org/1999/xhtml";
declare namespace hoax ="http://www.obdurodon.org/hoax";
declare namespace tei="http://www.tei-c.org/ns/1.0";
declare namespace m="http://www.obdurodon.org/model";
declare namespace xi="http://www.w3.org/2001/XInclude";
(:=====
The controller passes the location where the app is installed as the
value of the $exist:prefix parameter, which we use to construct a
path to the file to include. The second argument to request:get-parameter()
is a default location.
=====:)
declare variable $exist:prefix as xs:string := request:get-parameter("exist:prefix", "/apps");
(:=====
We added the xi namespace below to enable XIncludes.
Learn more about XIncludes on p. 35 of the eXist-db book (Siegel and Retter).
=====:)
declare variable $data as document-node() := request:get-data();

<xi:include href="{concat($exist:prefix, '/hoaXed/resources/includes/index.xhtml')}"/>
```

The code above begins by declaring the same namespaces as with other pages, followed by a declaration for the XInclude namespace, which is bound to the prefix `xi:`. The body of the XQuery is the single line that imports the preexisting HTML content. That file is located in the app at *resources/includes/index.xhtml* (*resources* is a common name for a subdirectory that contains static resources). Apps by default are installed under */db/apps*, so the full path is */db/apps/hoaXed/resources/includes/index.xhtml*, but users are allowed to install apps in alternative locations, and if you hard-code the full path the include will fail for users who use a location other than the default. For that reason, the controller retrieves the location where the app is installed automatically and passes it to the XQuery that constructs the path. That communication has three parts:

First, the location where the app is installed is automatically assigned to a variable called `$exist:prefix`. The controller declares that variable as `external`, which means that its value is determined externally to the controller itself (in this case it’s determined automatically by eXist-db):

```xquery
(: Part of controller.xql :)
declare variable $exist:path external;
``` 

This declaration is actually optional, that is, the variable is available automatically within the controller file even without the declaration, but declaring it is good practice because it helps document the use.

Second, when the controller forwards the model into the view, it needs to pass along the controller variables that the view needs to know about. This requires a modification of the view portion of the controller along the lines of:

```xquery
(: Part of controller.xql :)
<view>
  <forward url="{concat($exist:controller, '/views/', $exist:path, '-to-html.xql')}">
    <add-parameter name="exist:prefix" value="{$exist:prefix}"/>
  </forward>
  <forward url="{concat($exist:controller, '/views/', 'html-template.xql')}"/>
</view>
```

Third, the view file that uses the parameter needs to use `request:get-parameter()` to retrieve it and assign it to a variable. Accordingly, *views/index-to-html.xql* includes:

```xquery
(: Part of index-to-html.xql :)
declare variable $exist:prefix as xs:string := request:get-parameter("exist:prefix", "/apps");
```

The `request:get-parameter()` function takes two arguments: the name of the parameter being passed and a default to be used if the first value fails to resolve correctly. You may want to set the second value to something incorrect temporarily so that you can verify that the first value is being passed and retrieved correctly. Once you’ve done that, you can reset the second parameter to the actual eXist-db default. (If you don’t do that, you won’t be notified if your first value isn’t working, since eXist-db will silently fall back on the default second value.)

The included file looks like:

```html
<section xmlns="http://www.w3.org/1999/xhtml">
  <h2>About</h2>
  <p>This is a learning application called hoaXed, designed to help researchers 
    learn to create their own digital editions using eXist-db.</p>
  <p>You can try editing the HTML in this page to create your own application landing page.</p>
</section>
```

Because the controller first constructs the page-specific view and then passes it through the generic *html-template.xql* to wrap the HTML fragment with the boilerplate that will be part of every page (header, navigation, footer, adding also the required HTML `<html>`, `<head>`, `<title>`, and `<body>` elements), the browser now displays a complete and valid HTML page. It isn’t very attractive because you haven’t yet styled it with CSS, and you’ll do that in the next lesson. 

## Challenge question

Why does a request for `<http://localhost:8080/exist/apps/hoaXed>` (without the trailing slash) fail?