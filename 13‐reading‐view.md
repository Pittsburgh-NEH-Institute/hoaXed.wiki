## Recap

In Step 12 you wrote wrote *modules/titles.xql*, which produces the model information for the list of article titles with related bibliographic information (e.g., publication, date, etc.). Sample model output looks like:

```xml
<m:article>
  <m:id>GH-GNCCO-18581204</m:id>
  <m:title>Ghost Caught, A</m:title>
  <m:publisher>The Cabinet Newspaper</m:publisher>
  <m:date>December 4, 1858</m:date>
  <m:incipit>﻿The mystery of the ghost …</m:incipit>
</m:article>
```

You included this information in the model because you want it to appear in the formatted list of titles that the user will see, and the article title (`<m:title>`) uses the field you created in Step 12 to move definite and indefinite articles to the end of the title. In the example above, the original XML gives the title as “A Ghost Caught”, but your field returns instead “Ghost Caught, A”. This modification will eventually let you return an alphabetized list of titles that conforms to the convention of moving definite and indefinite articles to the end and not letting them affect the sorting.

You also wrote a temporary *views/titles-to-html.xql* file that transforms the model (in the model namespace) into HTML (in the HTML namespace). As a simplified temporary view, you transformed the model information into an HTML list, which looks like:

```html
<ul>
  <li>Ghost Caught, A</li>
  <li>GH-GNCCO-18581204</li>
  <li>The Cabinet Newspaper</li>
  <li>December 4, 1858</li>
  <li>﻿The mystery of the ghost …</li>
</ul>
```

This isn’t the way you want the list of titles to look in the finished site, and you’ll modify the formatting in Step 15, but for now you’ll work with this temporary representation.

## Goals

Your goal in this Step is to create a formatted reading view of each article, which means you’ll create new files for *modules/read.xql* and *views/read-to-html.xql*. So that your users can get to the reading views, though, you’ll first add links in the Titles page that will let the user click on a title in order to navigate to a reading view of the associated article.

## Adding links to the Titles page

### Nouns and verbs

The act of reading an article can be described by two things: 1) what you want to do (read, which is a verb) and 2) what you want to do it to (a specific article, which is a noun). The URL that will open the reading view can put either of those items first, and it can format each of them as either a path step or a query-string. That is, your choices for how to format the URL that will launch the reading view of an article include:

<!-- Backslash to prevent automatic link creation, since these aren’t real links -->

1. http\://path-to-app/read?id=GH-19CUK-18380120-P
1. http\://path-to-app/read/GH-19CUK-18380120-P
1. http\://path-to-app/GH-19CUK-18380120-P?action=read
1. http\://path-to-app/GH-19CUK-18380120-P/read

Because you control how your *controller.xql* file rewrites your URLs, all of these URLs could be used to point to the same location, which means that the choice of how to represent the URL does not affect the accessibility of your data or the organization of your database hierarchy. So how should you decide which one to use? Each of these approaches has its own advantages and disadvantages, and we’ve decided to use the first version for this project, so that the path will point to the module (*read*) and the URL will end in a query string (the part after the question mark) that specifies an `id` property with a value that is unique to the article you want to read. This means that later in this lesson we’ll write a *modules/read.xql* module (with accompanying *views/read-to-html.xql* view resource) and configure it to use the query-string `id` parameter to identify the XML resource to format and return for reading. Before we do that, though, we’ll modify the view of the titles list (*views/titles-to-html.xql*) so that clicking on a title will navigate to the appropriate reading URL.

### Linking from list of titles to reading views

Each of the source XML files includes a unique `@xml:id` attribute on the root element. For example, “A ghost caught” begins:

```xml
<TEI xmlns="http://www.tei-c.org/ns/1.0" xml:id="GH-GNCCO-18581204">
```

`@xml:id` values must begin with a letter and can contain only letters, digits, and three punctuation characters: hyphen, underscore, and dot. Because we plan to use the `@xml:id` on the root `<TEI>` element to identify a unique article in the corpus, these values must be unique, but otherwise we can use any values we want that conform to the restrictions on character makeup. The strategy we adopted here is that the identifier has three parts, separated by hyphens:

1. All identifiers begin with “GH” (for “ghost hoax”).
1. The second part represents the collection where the article was found. In the example above, “GNCCO” stands for “Gale nineteenth-century collections online”, located at [https://www.gale.com/primary-sources/nineteenth-century-collections-online](https://www.gale.com/primary-sources/nineteenth-century-collections-online).
1. The third part is usually an eight-digit date in ISO 8601 format, where the first four digits are the year, the next two are the month, and the last two  are the day of the month. (ISO is commercial and their published standards documents are expensive, but good basic summaries are freely available, e.g., at [Wikipedia](https://www.iso.org/iso-8601-date-and-time-format.html).) 

The date portion is intended to represent the date of publication, but because it is possible for two articles with the same publication date to appear in the same resource, we added a fourth field (a single upper-case letter) after a hyphen where needed. For example, the corpus contains values “GH-19CUK-18380120-G” and “GH-19CUK-18380120-P”. The choice of letter is ultimately arbitrary, as long as no two articles wind up with the same identifiers. We noticed a few inconsistencies in our identifiers, and in Real Life we would have edited them to make our use of the system more convenient, which would make it easier to debug any incorrect identifiers. In this case, though, because the inconsistencies do not impinge on the functionality, we did not prioritize correcting them.

The model is the same for Stage 13 as it was for Stage 12 because you are using the same portions of the data sources, but instead of rendering the identifier as a separate HTML `<li>`, as you did in Stage 12, in Stage 13 you’ll create an HTML link (an `<a>` element) with a link target URL that says “run *read.xql*, passing the identifier as the value of the `id` property”. The new view output of the list of titles now has entries like:

```html
<ul>
  <li><a href="read?id=GH-GNCCO-18581204">Ghost Caught, A</a></li>
  <li>The Cabinet Newspaper</li>
  <li>December 4, 1858</li>
  <li>﻿The mystery of the ghost …</li>
  </ul>
<ul>
```

and the relevant part of *views/titles-to-html.xql* now looks like:

```xquery
<html:section>{
for $item in $data//m:article
  let $id as xs:string := $item/m:id ! string()
  let $link as xs:string := '?id=' || $id
  let $title as xs:string := $item/m:title ! string()
  let $publisher as xs:string :=$item/m:publisher ! string()
  let $date as xs:string :=$item/m:date ! string()
  let $incipit as xs:string :=$item/m:incipit ! string()

  return
    <html:ul>
      <html:li>
        <html:a href="read{$link}">{$title}</html:a>
      </html:li>
      <html:li>{$publisher}</html:li>
      <html:li>{$date}</html:li>
      <html:li>{$incipit}</html:li>
    </html:ul>
}</html:section>
```

Note that we now prepend the string “?id=” to the retrieved identifier (line 4) and then construct a URL in the link by prepending “read” to that augmented identifier (line 13). The `||` in line 3 is the [concatenation operator](https://www.w3.org/TR/xpath-31/#id-string-concat-expr); it has the same meaning as using the `concat()` function, but in this context we find `||` easier to read. The curly braces in line 13 have their usual XQuery function, which means so the value of the `@href` attributes is formed by concatenating the literal string `"read"` with the value of the `$title` variable.

If you rebuild your app and reload, your list of article titles should look something like the following excerpt:

<img width="350" alt="Screenshot 2023-12-06 at 1 43 25 PM" src="https://github.com/Pittsburgh-NEH-Institute/hoaXed/assets/6233052/a9dc4537-9635-4fc3-8dda-388d57ac2edb">

The identifier is no longer it’s own line because it’s been incorporated as an `@href` attribute on the `<a>` link that is wrapped around the title text. Titles are green because that’s how our CSS styles HTML `<a>` elements. The relevant parts of *resources/css/hoax.css* are:

```css
:root {
    --background-color: #f3f7f5;
    --text-color: #444545;
    --title-color: darkgreen;
    --highlight-color: #ceded6
}
a:link {
    color: var(--title-color);
    text-decoration: none;
}
a:hover {
    background-color: var(--highlight-color);
}
```

(See [Using CSS custom properties (variables)](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties) for information about the indirect way we specify color above.)

## Creating a reading view

The links from the list of titles point to reading views of the documents, but those views don’t exist yet. We’ll start by creating *modules/read.xql*, verify that it finds the information we need in the specified XML source file, and then create *views.read-to-html.xql* to format it as HTML output, which will look like the following:

<img width="947" alt="Screenshot 2023-12-06 at 2 08 24 PM" src="https://github.com/Pittsburgh-NEH-Institute/hoaXed/assets/6233052/a2ac7415-7dcd-49f6-a837-96816a891a8f">

Writing a transformation from source XML to model and then to view requires first knowing what the view should look like, which is why we present it first in this lesson. In Real Life we would [wireframe](https://en.wikipedia.org/wiki/Website_wireframe) the output first, so that we could make design decisions before writing the code. The plans that led to the output above include the following:

* The header (project title, menu of links to major views) and footer (license information) are boilerplate that appears on all pages, and are supplied by *views/wrapper.xql*.
* The portion below the header and above the horizontal rule is the text of the article. It opens with the title and a bit of metadata (publication venue, date, word count), followed by the full text of the body, with enhancements described below.
* Mousing over the “ⓘ” after the title provides information about how to use the page. We opted for this type of interface because instructions are primarily for new users, and for experienced users who don’t need them they would squander valuable screen real estate. The mouse-over interface offers a compromise: it makes the instructions available at all times for new users, but in an economical and unobtrusive way.
* The XML source files tag references by type, and mousing over the text snippets inside green rectangles shows the reference type. This article has two “ghost” references and one “rapping” reference.
* The portion below the horizontal rule is based on the metadata portion of the model. It starts with a list of ghost references (there are multiple ghost-reference types in the corpus, but in this article the only one is simply “ghost”), and checking the box highlights the associated references in the body.
* The ghost references are followed by a table of place references with metadata about the places. This metadata is not part of the article XML; it is extracted by *modules/read.xql* from *data/aux_xml/places.xml* and inserted into the model. There are no person references in this article, but if there were, the reading view would present a similar table of persons.
* The boxed small text at the bottom of this portion of the page presents metadata about the original publication and the source we used to access it.

### Creating the model

The model is going to collect and return two types of information. First, it will return the full original TEI document in the TEI namespace. Second, it will collect metadata in the model namespace that you’ll eventually format as an enhancement to the reading view. The enhancement portion of the model for “A Ghost Caught” looks like the following:

```xml
<m:aux>
  <m:publisher>The Cabinet Newspaper</m:publisher>
  <m:date>December 4, 1858</m:date>
  <m:word-count>371</m:word-count>
  <m:ghost-references>
    <m:ghost-reference>ghost (2)</m:ghost-reference>
  </m:ghost-references>
  <m:places>
    <m:place xml:id="cardross">
      <m:name>Cardross</m:name>
      <m:type>neighborhood</m:type>
      <m:geo>55.9628546 -4.6486472</m:geo>
      <m:settlement>Dumbartonshire</m:settlement>
      <m:parent/>
    </m:place>
    <m:place xml:id="drumhead">
      <m:name>Drumhead</m:name>
      <m:type>haunted_house</m:type>
      <m:geo>55.97713888888889 -4.664861111111112</m:geo>
      <m:settlement/>
      <m:parent>Cardross</m:parent>
    </m:place>
  </m:places>
  <m:people/>
</m:aux>
```

Returning the full story as TEI XML (in the TEI, and not the model, namespace) blurs the model ~ view distinction. We nonetheless find it useful here because the reading view renders almost all of the TEI `<text>` and parts of the `<teiHeader>`, and we decided that transforming that wholesale, in a non-selective way, into the model namespace would complicate the code without adding any meaningful value. 

Our complete *modules/read.xql*, which we discuss in detail below, looks as follows:

```xquery
xquery version "3.1";
(: =====
Import functions
===== :)
import module namespace hoax ="http://www.obdurodon.org/hoaxed" at "functions.xqm";

(: =====
Declare namespaces
===== :)
declare namespace tei="http://www.tei-c.org/ns/1.0";
declare namespace m = "http://www.obdurodon.org/model";

declare namespace output = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option output:method "xml";
declare option output:indent "no";

(: =====
Retrieve controller parameters
Default path to data is xmldb:exist:///db/apps/hoaXed/data/hoax_xml
===== :)
declare variable $exist:root as xs:string := request:get-parameter("exist:root", "xmldb:exist:///db/apps");
declare variable $exist:controller as xs:string := request:get-parameter("exist:controller", "/hoaXed");
declare variable $path-to-data as xs:string := $exist:root || $exist:controller || '/data/hoax_xml//';

(: =====
Retrieve query parameters
===== :)
declare variable $id as xs:string? := request:get-parameter('id', ());
declare variable $term as xs:string? := request:get-parameter('term', ());

(: ====
Retrieve auxiliary data
==== :)
declare variable $gazetteer := doc($exist:root || $exist:controller || '/data/aux_xml/places.xml');
declare variable $pros := doc($exist:root || $exist:controller || '/data/aux_xml/people.xml');

(: ====
Retrieve article using $id
=== :)
declare variable $article as element(tei:TEI)? := 
    collection($path-to-data)/id($id)
    [ft:query(., $term, map{'fields':('word-count','formatted-publisher', 'formatted-date')})];

if ($article) then (: test for $article, not $id, because $id could be present but incorrect :)
    <m:result> 
        {$article => util:expand() (: $article is a full TEI document in tei namespace :) }
        <m:aux>
            <m:publisher>{ft:field($article, 'formatted-publisher')}</m:publisher>
            <m:date>{ft:field($article, 'formatted-date')}</m:date>
            <m:word-count>{ft:field($article, 'word-count')}</m:word-count>
            <m:ghost-references>{
                (: alphabetized distinct values of ghost references, with counts :)
                for $ghost-refs as xs:string* in ($article/descendant::tei:rs/@ref)[contains(., 'ghost')]
                group by $ref := $ghost-refs
                order by $ref
                return <m:ghost-reference>{concat($ref, ' (', count($ghost-refs), ')')}</m:ghost-reference>
            }</m:ghost-references>
            <m:places>{
                (: TODO: Create field to avoid having to navigate the leading hash :)
                for $place in $gazetteer//tei:place
                    [@xml:id = $article//tei:placeName[starts-with(@ref, '#')]/@ref ! substring(., 2)]
                return hoax:get-place-info($place)
            }</m:places>
            <m:people>{
                for $person in $pros//tei:person[@xml:id = 
                        $article//tei:persName/@ref[starts-with(., '#')] 
                        ! substring(., 2)]
                return hoax:get-person-info($person)}        
            </m:people>
        </m:aux>
    </m:result>
else 
    <m:no-result>None</m:no-result>
```

# djb: RESUME HERE
__


Tmp:

This should be a mostly fast forward tutorial, with some instruction when it comes to typeswitch. Since this is the first time we use it, we want to go into some depth, and then they can practice using it more on their own.

First: build the base model, enhance the fields by writing functions and defining/documenting those fields in collection.xconf. We should review development strategy and emphasize that we focus on one feature at a time, but don't go into detail with every field.

Next: build the view using typeswitch. reference XQuery for Humanists and talk about using XSLT.

Last: Add CSS and JS enhancements. Then, add links to the titles page using the view.

Topics to review: development strategies, fields

Topics to introduce: UX/UI (cursory) and typeswitch (in some depth)

