## Creating an XML view

When we were considering the level of data access we wanted for this project, we started by thinking about our audiences. Most people who would reuse the data in this project would do so for learning purposes via GitHub, so it was not essential to us to build machine-to-machine interactions into our functionality. If we wanted to do this, we could have written an Application Programming Interface, or API, which provides documentation for developers who want their applications to interact with our applications. This would make it easier for another researcher to use our data in their own research application, without having to download and host our data themselves.

Instead of this, to make it easy for someone viewing individual TEI XML source files without going through GitHub, we add this version as an option to view on the site in addition to the feature-rich reading view. This allows someone looking at the features to see how they were tagged in TEI, which is an essential part of the construction of the research data.

When you are deciding how users can and will access your project data, you might take a look at the Map of Early Modern London's [CodeSharing project](https://mapoflondon.uvic.ca/BLOG10.htm), which aimed to provide correct, contextualized TEI samples to users who were not yet familiar with encoding conventions. APIs require significantly more attention to questions of long term project sustainability, both for cost and time reasons.

## Goals

This view requires significantly less model-level processing, since we want to preserve all the TEI XML tags and display them for the user. In this section:

- pass the TEI XML article through the model unchanged
- format in HTML to display XML code
- add new links to our titles page

We could have linked directly to the XML without processing at all, and the browser would render the full XML file perfectly easily if it is told the file type. It cannot easily display both HTML and XML at the same time, though, so if we want to have our site navigation accessible while a user views the XML, we need to use some HTML code display elements instead. Providing the full XML file would be effective, but would require the user to open in a new page or use the back button. We think our solution provides the best of both user experiences. There are always these kinds of tradeoffs, it can be helpful to express them during project planning to ensure your decisions align with your research and user experience goals.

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

In this code, we are just declaring a variable for our title to make it a string, then returning an HTML section with an `<h2>` element for our title and a `<pre>` element to hold the code. We use the `serialize()` function so the document becomes one long string. If we put TEI elements in their hierarchical form inside of an HTML element, the browser would try to parse some of those elements differently, which makes the output unusable.

If you installed the HoaXed app in your *apps* directory on eXist-db, we should be able to view the output through this direct link: [http://localhost:8080/exist/apps/hoaXed/tei?id=GH-TIMES-18040113](http://localhost:8080/exist/apps/hoaXed/tei?id=GH-TIMES-18040113)

## Add links to the Articles page

To make this new view accessible to users without a direct link, we can add an XML link next to each existing article title in the Articles page. In *titles-to-html.xql*, we can update our first list item so it appears like this:

```xquery
<html:a href="read{$link}">{$title}</html:a> | <html:a href="tei{$link}">XML</html:a>
```

In the first `<html:a>` element we use the *read* module, and in the second, we use the *tei* module. We changed the link text to be informative, but other than those two changes, we are just reusing the same HTML code we wrote earlier. When we save this and open the app, we see new XML links next to each title. These could be styled to look more like buttons, but for now we will just leave them as text hyperlinks.

<img width="479" alt="image" src="https://github.com/Pittsburgh-NEH-Institute/hoaXed/assets/22054638/82fe4150-60a4-49a2-8049-f926e337eeef">

## Review

In this section we covered strategies for thinking about data access in your edition project. In this edition, we have a small corpus, practical application audience, and a very limited research scope, so access to individual TEI files was more important than machine-to-machine accessibility. The project’s sustainability plans also factored into the decision, as this project was funded by an educational grant rather than a research one. Finally, we made decisions about user interface that privileged a user's accessibility to other parts of the site without introducing any significantly new interfaces. One strategy we could have employed, but decided not to, is to display the TEI as part of the research interface. With only a few lines of code, this new reading interface could be incorporated to another reading view effectively. We want to emphasize that this modularity and interchangeability is a result of the strategic and iterative development patterns we have used, and that thinking about “minimum viable product” can be a helpful framework for starting the iterative cycle.