## Creating an XML view

When we were considering the level of data access we wanted for this project, we started by thinking about our audiences. We imagined the primary target audience as humans who would want to interact with the content, and people who wanted to go beyond our interface to reuse the data in their own work could find our original source files on GitHub. We did not intend that our site would be used meaningfully for machine-to-machine communication, but had we wanted to do that, we could have written an Application Programming Interface (API), which provides structured access and documentation for developers who want their applications to interact with our applications. An API would make it easier for another researcher to use our data in their own research application by retrieving it directly from our running application, without having to download and host copies of our source files themselves.

A user who wanted to reuse our corpus could do that most easily through our GitHub repo, but we decided to integrate support for reading individual TEI XML source files directly in our app, without going through GitHub. This type of access allows someone looking at our reading view to see how specific components were tagged in TEI, which is an essential part of the construction of the research data.

When you are deciding how users can and will access your project data, you might take a look at the Map of Early Modern London’s [CodeSharing project](https://mapoflondon.uvic.ca/BLOG10.htm), which aimed to provide correct, contextualized TEI samples to users who were not yet familiar with encoding conventions. APIs require significantly more attention to questions of long term project sustainability, including issues of both time and cost.

## Goals

An XML view requires significantly less model-level processing, since we want to preserve all the TEI XML tags and display them for the user. In this section, we:

- Pass the TEI XML article through to the model unchanged
- Format in HTML to display XML code
- Add new links to our titles page

Because browsers can render XML directly, we could have linked directly to our XML without processing at all. That approach, though, would have shown only the original TEI XML; it could not easily display our site navigation alongside the XML, which requires HTML that we construct. We opted to render the raw XML view inside an HTML wrapper as a way of supported access to source XML without leaving the functionality and the look and feel of the app. This is a common type of trade-off, and it can be helpful to explore the options explicitly during project planning to ensure that your decisions align with your research and user experience goals.

To be sure, nothing in your decision prevents users from accessing the raw TEI XML in your GitHub repo or from loading it directly in a browser, bypassing the link to it from within your app. The features of an interface compete for user attention, and what ultimately winds up inside an interface expresses developer decisions about what to foreground. Our presentation of the source XML inside the app context reflects our expectation that this is the view that will be most valuable to our users, but it does not preclude their accessing the files in other ways should they wish to do so.

## Model

In a new file under the *modules* subdirectory, we create and save *tei.xql*. Then, we copy over namespace and variable declarations from our other modules.

```xquery
xquery version "3.1";
import module namespace hoax ="http://www.obdurodon.org/hoaxed" at "../modules/functions.xqm";

declare namespace tei="http://www.tei-c.org/ns/1.0";

declare variable $id as xs:string := request:get-parameter('id', ());
declare variable $exist:root as xs:string := request:get-parameter("exist:root", "xmldb:exist:///db/apps");
declare variable $exist:controller as xs:string := request:get-parameter("exist:controller", "/hoaXed");
declare variable $path-to-data as xs:string := $exist:root || $exist:controller || '/data/hoax_xml/';
declare variable $doc := collection($path-to-data)/id($id);

$doc
```

After we declare all relevant variables to construct our path and fetch the ID from the URL, we use those to return the full TEI document. That’s all we have to do!

## View

We take a similar approach in the *views* subdirectory, where we create *tei-to-html.xql* and add our normal variable and namespace declarations.

```xquery
declare namespace html="http://www.w3.org/1999/xhtml";
declare namespace hoax ="http://www.obdurodon.org/hoax";
declare namespace tei="http://www.tei-c.org/ns/1.0";


declare variable $data as document-node() := request:get-data();
let $title := $data//tei:titleStmt/tei:title ! string()
return
<html:section>
    <html:h2>{$title}</html:h2>
        <html:pre class="tei"><html:code>{serialize($data)}</html:code></html:pre>
</html:section>
```

In this code, we return the string value of the article title as an HTML `<h2>` element and the entire TEI document as an HTML `<pre>` element. If we were to include the source TEI XML in its original form inside our page, a browser would try to interpret angle brackets inside the TEI as markup, and because it doesn’t know how to interpret TEI elements, the result would not be usable. We avoid that issue by using the XPath `serialize()` function to transform the TEI XML into a string. The `serialize()` function converts XML reserved characters (most importantly angle brackets and ampersands) into XML/HTML entities (for example, an opening angle bracket is represented by `&lt;`, which the browser will then render as `<`). You don’t to worry about transforming specific *reserved characters*; the `serialize()` function takes care of that for you.

If you installed the *hoaXed* app (the current Stage 14 version or a later one) in your *apps* directory on eXist-db, we should be able to view the output through this direct link: [http://localhost:8080/exist/apps/hoaXed/tei?id=GH-TIMES-18040113](http://localhost:8080/exist/apps/hoaXed/tei?id=GH-TIMES-18040113)

## Add links to the Articles page

# djb: RESUME HERE

You want to make this new view accessible to users from a list of titles, just like the reading view, and you can do that by modifying the list of titles to include that additional link. You don’t have to change the model for the titles page because the information is already available; you just need to modify *titles-to-html.xql* so that, for example, the list items will be created by:

```xquery
<html:a href="read{$link}">{$title}</html:a> | <html:a href="tei{$link}">XML</html:a>
```

The two HTML `<a> elements, which create the clickable links, observe the same structure: the `@href` attribute tells the browser what to load when the user clicks and the content of the `<a>` element tells the user what will happen. The first `<html:a>` element invokes the *read* module and shows the title of the article, and in the second, we use the *tei* module. We changed the link text to be informative, but other than those two changes, we are just reusing the same HTML code we wrote earlier. When we save this and open the app, we see new XML links next to each title. These could be styled to look more like buttons, but for now we will just leave them as text hyperlinks.

<img width="479" alt="image" src="https://github.com/Pittsburgh-NEH-Institute/hoaXed/assets/22054638/82fe4150-60a4-49a2-8049-f926e337eeef">

## Review

In this section we covered strategies for thinking about data access in your edition project. In this edition, we have a small corpus, practical application audience, and a very limited research scope, so access to individual TEI files was more important than machine-to-machine accessibility. The project’s sustainability plans also factored into the decision, as this project was funded by an educational grant rather than a research one. Finally, we made decisions about user interface that privileged a user's accessibility to other parts of the site without introducing any significantly new interfaces. One strategy we could have employed, but decided not to, is to display the TEI as part of the research interface. With only a few lines of code, this new reading interface could be incorporated to another reading view effectively. We want to emphasize that this modularity and interchangeability is a result of the strategic and iterative development patterns we have used, and that thinking about “minimum viable product” can be a helpful framework for starting the iterative cycle.