[ Review needed ]
# Review
In the previous sessions, we created model, view, and wrapper scripts that work together (because of the controller!) to deliver a dynamic HTML page to the user that includes a list of titles. We also created an “index” or home page that users land on, navigation links for our featured modules, and CSS to style the HTML pages.

## Yet another acronym - MVP

With this framework in place, we can begin to develop features into their “minimum viable product” or MVP form. MVP is a project management term popularized by product managers in the enterprise software development field. The idea is that some software products should be built iteratively, with each successive phase of work bringing new value to an already functional product. While this enterprise software development approach primarily prefers this for profit reasons, it can be a useful model for humanists because it allows you to troubleshoot as a user of your application. This makes sense because in most cases, you are (or are part of) your own audience. If something doesn’t work well for you, the sooner you can iterate and improve on it, the better.

How do we conceptualize “minumum” and “viable” for this project? This is completely up to each project’s own standards: if you plan to make your MVP available to the public, those two terms will have a significantly different threshold for acceptability. If, like us, you plan to make it available only to your first users (yourself and a team member or colleague), the standard can be lower. For our project, MVP was the stage at which a user could reasonably answer a simple research question related to that feature using the web interface. For example, “does the corpus include any reference to Charles Dickens?” can be answered after this stage because we developed a feature that exposes the prosopography. 

In this stage, you will create the MVP for two new features that will eventually contribute to our map visualization and prosopography reading annotations in the final product. By developing the model to source, format, and display the information in the `persons.xml` and `places.xml` data files, we are creating the first usable resource on our way to creating advanced features that support research objectives.

# Goals
- Create human-readable tables to facilitate data exploration of the prosopography and gazetteer
- Lay groundwork for future features like reading view and maps
- Learn `typeswitch`, an XQuery expression used in many of the *view* modules in this application

# Building the model

To start building the model, I first revisited the data in my prosopography and gazetteer files to determine what information and structure would be most useful. I settled on a model that treated each individual and place as a single entity, but for more hierarchical data, you may need to represent the relationships in a more complex way. We give one example of this in the model for gazetteer, as places can sometimes have a “parent place”. When creating the model, we want to think about which data are relevant to the research and features we want to build. If the information is not present in the XML files, this is a good moment to revisit markup and create that data.

## _places.xql_

```
xquery version "3.1";
(:=====
Declare namespaces
=====:)
declare namespace hoax = "http://www.obdurodon.org/hoaxed";
declare namespace m = "http://www.obdurodon.org/model";
declare namespace tei = "http://www.tei-c.org/ns/1.0";
declare namespace html="http://www.w3.org/1999/xhtml";
(:=====
Declare global variables to path
=====:)
declare variable $exist:root as xs:string := 
    request:get-parameter("exist:root", "xmldb:exist:///db/apps");
declare variable $exist:controller as xs:string := 
    request:get-parameter("exist:controller", "/hoaXed");
declare variable $path-to-data as xs:string := 
    $exist:root || $exist:controller || '/data';

declare variable $gazeteer as document-node() := 
    doc($exist:root || $exist:controller || '/data/aux_xml/places.xml');

<m:places>{
for $entry in $gazeteer/descendant::tei:place
let $place-name as xs:string+ := $entry/tei:placeName ! string()
let $geo as element(tei:geo)? := $entry/tei:location/tei:geo
let $lat as xs:string := substring-before($geo, " ")
let $long as xs:string := substring-after($geo, " ")
let $parent as xs:string? := $entry/parent::tei:place/tei:placeName[1] ! string()
return
    <m:placeEntry>
        {$place-name !  <m:placeName>{.}</m:placeName>}
        <m:geo>
            <m:lat>{$lat}</m:lat>
            <m:long>{$long}</m:long>
        </m:geo>
        {$parent ! <m:parentPlace>{.}</m:parentPlace>}
    </m:placeEntry>
}</m:places>
```

Much of this should look familiar by this stage, as we’re reusing a lot of code to declare global variables for paths, using the `m` model namespace, and writing a FLWOR expression. When we declare the `$parent` variable, we are finding the first parent node with XQuery.

## Challenge question

What happens here when an entry’s parent node doesn’t have a `tei:placeName` element? What might that mean for future processing? How do we decide when to use empty elements for missing data?

## _people.xql_

```
xquery version "3.1";
(:=====
Declare namespaces
=====:)
declare namespace hoax = "http://www.obdurodon.org/hoaxed";
declare namespace m = "http://www.obdurodon.org/model";
declare namespace tei = "http://www.tei-c.org/ns/1.0";
declare namespace html="http://www.w3.org/1999/xhtml";
(:=====
Declare global variables to path
=====:)
declare variable $exist:root as xs:string := 
    request:get-parameter("exist:root", "xmldb:exist:///db/apps");
declare variable $exist:controller as xs:string := 
    request:get-parameter("exist:controller", "/hoaXed");
declare variable $path-to-data as xs:string := 
    $exist:root || $exist:controller || '/data';
declare variable $pros as xs:string := $exist:root || $exist:controller || '/data/aux_xml/persons.xml';


<m:persons>
{
    for $person in doc($pros)/descendant::tei:listPerson/*
    let $surname := $person/tei:persName/tei:surname
    let $forename := $person/tei:persName/tei:forename => string-join(' ')
    let $abt := $person//tei:bibl ! normalize-space(.)
    let $job := $person//tei:occupation ! normalize-space(.)
    let $role := $person/@role ! string()
    let $gm := $person/@sex ! string()
    return
        <m:entry>
            <m:name>{string-join(($surname, $forename), ', ')}</m:name>
            <m:about>{$abt}</m:about>
            <m:job>{$job}</m:job>
            <m:role>{$role}</m:role>
            <m:gm>{$gm}</m:gm>
        </m:entry>
}
</m:persons>
```

Our prosopography entries have a less hierarchical structure anyway, so this relatively flat data is sufficient to capture all relevant information. In the `<m:name>` element we are doing some string surgery on the surname and forename. While we could do this in the variable declaration above, we chose to separate them so they are usable independently in the future. We may want to sort entries by surname, for example, and having that data available independently is important.

# Building the views

To display this data, we want to use an HTML table. A table is a type of data visualization, so it is important to understand the implicit assumptions you inherit when showing the data to a user in this way. If there are places or people who have an outsize representation in the actual corpus, that information will not be present when you give a list of every person and place mentioned. In future iterations of this visualization, perhaps it could be worthwhile to consider adding calculated counts for each mention or reference. For now, we simply want to be able to answer questions about to whom and where the corpus generally refers, to generate avenues for further data exploration, and to lay the groundwork for enhanced reading and mapping features. There is not a neutral or universally “true” way to display data, including in a table, so bear that in mind as you choose the order and presentation of this information.

## Using the *typeswitch* expression

Recursive `typeswitch` expressions are a useful XQuery feature that mimics some of the powerful XML-to-XML transformation power of XSLT. It is possible, and in some cases preferable, to use XSLT in your eXist-db application. In this course, we chose to avoid XSLT for teaching purposes, as we did not have time to teach it and it would have been a limiting prerequisite. The recursive *typeswitch* can only match element names, whereas XSLT can effectively match on attributes or element context, making XSLT the more declarative approach. Whether you use XQuery or XSLT is a project-dependent choice, but for most purposes `typeswitch` expressions are able to replicate the speed and ease of XSLT when transforming XML documents. We introduce `typeswitch` here, but use it more extensively in stage [13-reading-view](https://github.com/Pittsburgh-NEH-Institute/hoaXed/wiki/13%E2%80%90reading%E2%80%90view).

We recommend reading **8.4.1 Transforming Data with Recursive Typeswitch** starting on page 179 of _XQuery for Humanists_ before attempting this section. We will follow the same steps they do to construct our view pages, so feel free to use the code examples below as you read along.

```
declare function local:dispatch($node as node()) as item()* {
    typeswitch($node)
  case text() return $node
    (: change nothing, return the text:)
  case element(m:places) return local:table($node)
    (: apply the local:table function to the m:places elements:)
        case element(m:placeEntry) return local:row($node)
    (:apply the local:row function to the m:placeEntry elements:)
        case element(m:placeName) return local:placeName($node)
    (: apply the local:placeName function to the m:placeName elements:)
        case element (m:lat) return local:cell($node)
    (: apply the local:cell function to the m:lat elements:)
        case element (m:long) return local:cell($node)
    (: apply the local:cell function to the m:long elements:)
        case element (m:parentPlace) return local:cell($node)
    (: apply the local:cell function to the m:parentPlace elements:)
        default return local:passthru($node)
    (: apply the local:passthru function to any elements not addressed 
     : by a case above :)
;
```

On first glance, this looks like a complex function, and it is. The key to its power lies with recursion. Let's take a look at the `local:passthru` function:

```
declare function local:passthru($node as node()) as item()* {
    for $child in $node/node() return local:dispatch($child)
};
```

In human language, when this function is invoked, it says “for every child node of whatever element is passed to us (down to the very text nodes!), run the `local:dispatch` function with that child node as input.” This function contains our typeswitch expression, so every single element will be checked against the cases we listed. Even for a prosopography with thousands of entries, this code would work to create an HTML table of the data.

Below is the full set of functions used, including those that add the HTML elements that we excluded above for clarity.

## _places-to-html.xql_

```
xquery version "3.1";
(:=====
Declare namespaces
=====:)
declare namespace hoax = "http://www.obdurodon.org/hoaxed";
declare namespace m = "http://www.obdurodon.org/model";
declare namespace tei = "http://www.tei-c.org/ns/1.0";
declare namespace html="http://www.w3.org/1999/xhtml";

(:=====
the function request:get-data(); is an eXist-specific XQuery
function that we use to pass data among XQuery scripts via 
the controller.
=====:)
declare variable $data as document-node() := request:get-data();

declare function local:dispatch($node as node()) as item()* {
    typeswitch($node)
        case text() return $node
        case element(m:places) return local:table($node)
        case element(m:placeEntry) return local:row($node)
        case element(m:placeName) return local:placeName($node)
        case element (m:lat) return local:cell($node)
        case element (m:long) return local:cell($node)
        case element (m:parentPlace) return local:cell($node)
        default return local:passthru($node)
};

declare function local:table($node as element(m:places)) as element(html:table){
    <html:table id="places">
        <html:tr>
            <html:th>Placename</html:th>
            <html:th>Latitude</html:th>
            <html:th>Longitude</html:th>
            <html:th>Parent place</html:th>
        </html:tr>
        {local:passthru($node)}
    </html:table>
};
declare function local:row ($node as element(m:placeEntry)) as element(html:tr){
    <html:tr>{local:passthru($node)}</html:tr>
};
declare function local:cell ($node as element()) as element(html:td){
    <html:td>{local:passthru($node)}</html:td>
};
declare function local:placeName($node as element(m:placeName)) as element(html:td)? {
    if (not($node/preceding-sibling::m:placeName))
    then 
        <html:td>{string-join($node/../m:placeName, "; ")}</html:td>
    else ()
};
declare function local:passthru($node as node()) as item()* {
    for $child in $node/node() return local:dispatch($child)
};
local:dispatch($data)
```

While writing these functions, we used this [Wiki](https://en.wikibooks.org/wiki/XQuery/Typeswitch_Transformations), and you can see the patterns mirrored in the code above. Below we discuss how this pattern differs from the pattern in _XQuery for Humanists_.

In the _XQuery for Humanists_ example code (pages 182-191), they declare a single function that includes a FLWOR expression that returns a typeswitch expression with cases for all the TEI elements they wish to process. In our example, we create functions that hold the “instruction” for each case, along with functions to “dispatch” those instructions and a default “pass thru”. We find this approach more readable as the code becomes longer.

Below is the code we use for the _people-to-html.xql_, notice that we reuse some of the patterns above.

```
xquery version "3.1";
(:=====
Declare namespaces
=====:)
declare namespace hoax = "http://www.obdurodon.org/hoaxed";
declare namespace m = "http://www.obdurodon.org/model";
declare namespace tei = "http://www.tei-c.org/ns/1.0";
declare namespace html="http://www.w3.org/1999/xhtml";

(:=====
the function request:get-data(); is an eXist-specific XQuery
function that we use to pass data among XQuery scripts via 
the controller.
=====:)
declare variable $data as document-node() := request:get-data();

declare function local:dispatch($node as node()) as item()* {
    typeswitch($node)
        case text() return $node
        case element(m:persons) return local:table($node)
        case element(m:entry) return local:row($node)
        case element(m:name) return local:cell($node)
        case element (m:about) return local:cell($node)
        case element (m:job) return local:cell($node)
        case element (m:role) return local:cell($node)
        case element (m:gm) return local:cell($node)
        default return local:passthru($node)
};

declare function local:table($node as element(m:persons)) as element(html:table){
    <html:table>
    <html:tr>
        <html:th>Name</html:th>
        <html:th>About</html:th>
        <html:th>Job</html:th>
        <html:th>Role</html:th>
        <html:th>Sex</html:th>
    </html:tr>
    {local:passthru($node)}
    </html:table>
};
declare function local:row ($node as element(m:entry)) as element(html:tr){
    <html:tr>{local:passthru($node)}</html:tr>
};
declare function local:cell ($node as element()) as element(html:td){
    <html:td>{local:passthru($node)}</html:td>
};
declare function local:passthru($node as node()) as item()* {
    for $child in $node/node() return local:dispatch($child)
};
local:dispatch($data)
```

## Summary

In this section, we cover the concept of MVP (minimum viable product) as a tool for iterative design. We also introduce the `typeswitch` expression in XQuery, which we use to transform data from model to HTML for the view component of our MVC architecture. All code explored in this section is available in the [08-people-places-mvp](https://github.com/Pittsburgh-NEH-Institute/hoaXed/tree/08-people-places-mvp) branch.