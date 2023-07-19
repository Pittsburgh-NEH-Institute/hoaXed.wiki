## Recap

In earlier lessons you wrote code to return a user-specified page. You’ll use those same methods in this lesson, but augment them with some new XML and XQuery/eXist-db features.

## Goals

Websites typically have a default page that loads when the user doesn’t ask for a specific page by name. The default page has a filename, like any other page, and it can be called with that name, but it doesn’t have to be. For example, if your app is going to be located at <http://localhost:8080/exist/apps/hoaXed/>, you already know how to obtain a list of article titles with <http://localhost:8080/exist/apps/hoaXed/titles>. The default main page that you create in this lesson will be called *index* (thus *modules/index.xql* and *views/index-to-html.xql*), and you’ll be able to access it at <http://localhost:8080/exist/apps/hoaXed/index>, but you’ll also be able to access it by default if all you ask for is <http://localhost:8080/exist/apps/hoaXed/>.

The index page can use XQuery to extract and format information from data sources, just like any other page, but in this app the index page will be static, so that a request for it will return content that has already been written out in full, and that does not need to retrieve and process information from a corpus of sources. You’re going to use XInclude, an XML technology, to manage that content.

## How the controller finds the main page

You may recall that *controller.xql* uses an `if/then/else` operation to process three types of requests: a request that doesn’t specify a resource, a request that specifies a resource that does not contain a dot, and a request that specifies a resource that does specify a dot. You used the second type, requests without a dot, when you wrote the code to process a request for <http://localhost:8080/exist/apps/hoaXed/titles>. You don’t normally request files with a dot explicitly, but the *views/html-template.xql* file that you wrote in lesson 5 includes a couple of HTML `<img>` elements that use `@src` attributes to point to the files that contain the images to be inserted into the output. Those filenames contain dots (e.g., *icon.png* in `<img src="icon.png" width="35" style="margin-right:1em;"/>`), and the controller fetches those files directly.

The relevant part of the controller begins by checking whether the URL specifies a resource at all:

```xquery
if ($exist:resource eq '') then
  <dispatch xmlns="http://exist.sourceforge.net/NS/exist">
    <redirect url="index"/>
  </dispatch>
```

The variable `$exist:resource` is automatically predefined as the part of the URL after the last slash. This means that if the URL entered by the user is `<http://localhost:8080/exist/apps/hoaXed/titles>`, the value of `$exists:resource` is `titles`. If, though, the user enters `<http://localhost:8080/exist/apps/hoaXed/>` there is nothing after the last slash, that is, the value is the empty string, represented here by single quotation marks with nothing between them. When that happens the controller uses the `<redirect>` instruction to rewrite the original URL by appending the string `index` to it, as if the user had entered `<http://localhost:8080/exist/apps/hoaXed/index>`. The use of `<redirect>` (instead of `<forward>`) means that the rewritten value is then passed through the controller again, which processes it similarly to the way it processes a request for any other specific page.

# djb: Resume here

 for a

## Creating the model

Perhaps surprisingly, 

# Notes
- we're writing an essentially empty 'home' page in the model namespace, why do that?
- introduce and use x:includes (pg 35 Siegel and Retter)
- create resource and include subdirectories
- address controller section that makes index the default when no resource is passed

## Challenge question

Why does a request for `<http://localhost:8080/exist/apps/hoaXed>` (without the trailing slash) fail?