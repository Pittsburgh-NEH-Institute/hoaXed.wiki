## Creating an XML view

### Target audience

When we were considering the types of data access we wanted to prioritize for this project we started by thinking about our audiences. We imagined the primary target audience as humans who would want to interact with a formatted view of the content—that is, people who would want to select and read individual articles one at a time, and for whom direct access to the raw TEI XML data files would be less important. A different type of user, who didn’t care about our interface and wanted just to reuse our data in their own work, could do so by accessing our original source files on GitHub. We did not intend that our site would be used primarily for machine-to-machine communication (such as by an aggregator who might want to intermix our TEI XML source files with TEI XML from other projects), but had we wanted to do that, we could have written an Application Programming Interface (API), which provides structured access and documentation for developers who want their applications to interact with our application. An API would make it possible for another researcher to use our data in their own research application by retrieving it directly from our running application, without having to download and host copies of our source files themselves. That sort of access might be especially useful with data that is subject to change, since an API call would always access the latest version, but that consideration doesn’t apply to our app.

A user who wanted to reuse our entire corpus could do that most easily through our GitHub repo, but we anticipated that some users might want also to check how we tagged individual moments in individual documents that they were reading in a formatted view. To support that type of casual, selective interaction we decided also to integrate support for reading individual TEI XML source files directly inside our app (and therefore inside the context of our navigation menu), without going through GitHub.

When you are deciding how users can and will access your project data, you might take a look at the Map of Early Modern London’s [CodeSharing project](https://mapoflondon.uvic.ca/BLOG10.htm), which aimed to provide correct, contextualized TEI samples to users who were not yet familiar with encoding conventions. APIs require significant attention to questions of long term project sustainability, including issues of both time and cost.

### Thinking about an XML view

An XML view requires very little model-level processing, since we want to preserve all the TEI XML tags and display them for the user. In this Lesson you will write code to:

- Pass the TEI XML article through the model to the view unchanged
- Transform the TEI XML into HTML that renders the original XML markup, angle brackets and all
- Add new links from the Titles page to support on-click access to the XML views

Because browsers can render XML directly, you could link directly to the TEI XML source files without any transformation or other processing. That approach, though, would show only the original TEI XML; it could not easily display the HTML-formatted site navigation and other header or footer information alongside the XML. For that reason, we decided to render the raw XML view inside an HTML wrapper as a way of supporting access to source XML without leaving the functionality and the look and feel of the app. This is a common type of trade-off, and it can be helpful to explore the options explicitly during project planning to ensure that your decisions align with your research and user experience goals. 

To be sure, nothing in your decision prevents users from accessing the raw TEI XML in your GitHub repo or from loading it directly in a browser, bypassing the link to it from within your app. Because, though, the interactive features of an interface compete for user attention, what ultimately gets included in an interface reflects developer decisions about what types of access to prioritize and foreground. Our presentation of the source XML inside the app context reflects our expectation that this is the view that will be most valuable to our users, but our decision does not preclude their accessing the files in other ways should they wish to do so.

### Constructing the model

In a new file under the *modules* subdirectory you should create and save *tei.xql*. At the top of that file, copy over namespace and variable declarations from your other modules:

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

After you declare all relevant variables to construct your path and retrieve the `id` value from the URL, you can use that information to access and return the full TEI document. That’s all you have to do to make the full source XML file available to the view, complete with the original TEI markup! 

### Constructing the view

In the *views* subdirectory you should create *tei-to-html.xql* and add the usual variable and namespace declarations:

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

In this code you return the string value of the article title as an HTML `<h2>` element and the entire TEI document as an HTML `<pre>` element. If you were to include the source TEI XML in its original form inside the page, a browser would try to interpret angle brackets inside the TEI as markup, and because it doesn’t know how to interpret and render TEI elements, the result would not be usable. You avoid that problem by using the XPath `serialize()` function to transform the TEI XML into a string. The `serialize()` function converts XML *reserved characters* (most importantly, the angle brackets and ampersands) into XML/HTML entities—for example, an opening angle bracket is represented by `&lt;`, which the browser will then render as `<`. You don’t have to worry about transforming specific reserved characters; the `serialize()` function takes care of that for you.

If you installed the *hoaXed* app (the current Stage 14 version or a later one) in your *apps* directory on eXist-db, once you’ve added the model and view code above you should be able to view the output through this direct link: [http://localhost:8080/exist/apps/hoaXed/tei?id=GH-TIMES-18040113](http://localhost:8080/exist/apps/hoaXed/tei?id=GH-TIMES-18040113)

### Add links to the Titles page

You want to make your new angle-bracketed XML view accessible to users from your list of titles, just like the reading view, and you can do that by modifying the page that already renders the list of titles to include additional links. You don’t have to change the model for the Titles page because the necessary information is already available; you need only to modify the *titles-to-html.xql* view file so that the line that creates the list items will look something like:

```xquery
<html:a href="read{$link}">{$title}</html:a> | <html:a href="tei{$link}">XML</html:a>
```

The two HTML `<a>` elements, which create the clickable links, observe the same structure: the `@href` attribute tells the browser what to load when the user clicks and the content of the `<a>` element tells the user in human language what the link represents. The first `<html:a>` element shows the user the title of the article and connects to the *read* module when clicked. The second link shows the string “XML” and connects to the *tei* module. When you save these changes and open the app, you’ll see new XML links next to each title. These could be styled to look more like buttons, if you prefer, but for now we’ve left them as plain text:

<img width="479" alt="image" src="https://github.com/Pittsburgh-NEH-Institute/hoaXed/assets/22054638/82fe4150-60a4-49a2-8049-f926e337eeef">

### Summary

In this section you explored ways of thinking about data access in your edition project. This edition has a small corpus, a reading-oriented presentation, and a narrowly defined research scope, which led us to conclude that a reading-oriented, in-app presentation of individual TEI XML source files was more important than machine-to-machine accessibility to the corpus as a whole. Nothing in our decision prevents users who care about the corpus of raw TEI XML as a whole from retrieving our open-access files from GitHub, but we envisioned our primary audience as persons who would use (rather than reuse) our data. 

Once we have two views of the same source (reading view, XML view) we can think about how to organize them. Some edition projects render multiple views side by side—not only a formatted reading view and a raw XML view, but also (if intellectual property rights permit) a photographic facsimile of the original source. Displaying the formatted reading view side by side with the XML view in this project could reuse much of the the code that you’ve already written. This modularity and interchangeability of the code components reflects the strategic and iterative development patterns we used, and thinking first about “minimum viable product” can be a helpful way of launching that iterative cycle.