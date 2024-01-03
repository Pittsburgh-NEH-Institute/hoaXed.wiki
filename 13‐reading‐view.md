## Recap

In Step 12 you wrote wrote *modules/titles.xql*, which creates the model information for the list of article titles with related bibliographic information (e.g., publication, date, etc.). Your sample model output looked like:

```xml
<m:article>
  <m:id>GH-GNCCO-18581204</m:id>
  <m:title>Ghost Caught, A</m:title>
  <m:publisher>The Cabinet Newspaper</m:publisher>
  <m:date>December 4, 1858</m:date>
  <m:incipit>﻿The mystery of the ghost …</m:incipit>
</m:article>
```

You included this information in the model because you want it to appear in the formatted list of titles that the user will see, and the article title (`<m:title>`) uses the field you created in Step 12 to move definite and indefinite articles to the end of the title. For example, the original XML of the item above gives the title as “A Ghost Caught”, but your field returns instead “Ghost Caught, A”. This modification will eventually let you produce an alphabetized list of titles that conforms to the convention of moving definite and indefinite articles to the end and not letting them affect the sorting.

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

This isn’t the way you want the list of titles to look in the finished site, and you’ll modify the HTML structure to produce that finished view in Step 15, but for now you’ll work with this temporary representation.

## Goals

Your goal in this Step is to create a formatted reading view of each article, which means you’ll create new files for *modules/read.xql* and *views/read-to-html.xql*, as well as some new functions (in *modules/functions.xqm*) and fields (in *collection.xconf*) that will be used to construct the reading view. So that your users can get to the reading views, though, you’ll first add links in the Titles page that will let the user click on a title in order to navigate to a reading view of the associated article.

This lesson is long because it does a lot of work, so if seems like more than you want to absorb in a single sitting, feel free to follow the hierarchy and read it in stages.

## Adding links to the Titles page

### Nouns and verbs

The act of reading an article can be described by two things: 1) what you want to do (*read*, which is a verb) and 2) what you want to do it to (*a specific article*, which is a noun). The URL that will open the reading view can put either of those items first, and it can format each of them as either a path step or a query-string. That is, your choices for how to format the URL that will launch the reading view of an article include:

<!-- Backslash to prevent automatic link creation, since these aren’t real links -->

1. http\://path-to-app/read?id=GH-19CUK-18380120-P
1. http\://path-to-app/read/GH-19CUK-18380120-P
1. http\://path-to-app/GH-19CUK-18380120-P?action=read
1. http\://path-to-app/GH-19CUK-18380120-P/read

Because you determine how the *controller.xql* file will rewrite your URLs, all of the examples above could be used to point to the same location, which means that the choice of how to represent the URL does not affect the accessibility of your data or the organization of your database hierarchy. So how should you decide which one to use? Each of these approaches has its own advantages and disadvantages, and we’ve decided to use the first (verb-first) version for this project, so that the path will point to the module (*read*) and the URL will end in a query string (the part after the question mark) that specifies an `id` property with a value that is unique to the article you want to read. This means that later in this lesson we’ll write a *modules/read.xql* resource (with accompanying *views/read-to-html.xql* view resource) and configure it to use the query-string `id` parameter to identify the XML resource to format and return for reading. Before we do that, though, we’ll modify the view of the titles list (*views/titles-to-html.xql*) so that clicking on a title will navigate to the appropriate reading URL.

### Linking from list of titles to reading views

Each of the source XML files includes a unique `@xml:id` attribute on the root element. For example, “A Ghost Caught” begins:

```xml
<TEI xmlns="http://www.tei-c.org/ns/1.0" xml:id="GH-GNCCO-18581204">
```

`@xml:id` values must begin with a letter and can contain only letters, digits, and three punctuation characters: hyphen, underscore, and dot. Because we plan to use the `@xml:id` on the root `<TEI>` element to identify a single article in the corpus, these values must be unique, but otherwise we can use any values we want that conform to the restrictions on character makeup. The strategy we adopted for this project is that the identifier has three main parts, separated by hyphens:

1. All identifiers begin with “GH” (for “ghost hoax”).
1. The second part represents the collection where we found the article. In the example above, “GNCCO” stands for “Gale nineteenth-century collections online”, located at [https://www.gale.com/primary-sources/nineteenth-century-collections-online](https://www.gale.com/primary-sources/nineteenth-century-collections-online).
1. The third part is usually an eight-digit date in ISO 8601 format, where the first four digits are the year, the next two are the month, and the last two  are the day of the month. (ISO is commercial and their published standards documents are expensive, but good basic summaries are freely available, in this case at the [Wikipedia ISO 8601 page](https://en.wikipedia.org/wiki/ISO_8601).) 

The date portion is intended to represent the date of publication, but because it is possible for two articles with the same publication date to appear in the same resource, we added a fourth field (a single upper-case letter) after a hyphen where needed. For example, the corpus contains values “GH-19CUK-18380120-G” and “GH-19CUK-18380120-P”. The choice of letter is arbitrary, as long as no two articles wind up with the same identifiers. We noticed a few inconsistencies in our identifiers, and in Real Life we would have edited them to resolve any discrepancies, since a truly consistent system is easier for humans to understand, and therefore helpful should we need to debug any incorrect identifiers. In this case, though, because the inconsistencies do not impinge on the functionality, we did not prioritize correcting them.

The model is the same for Stage 13 as it was for Stage 12 because you are using the same portions of the data sources, but instead of rendering the identifier as a separate HTML `<li>`, as you did in Stage 12, in Stage 13 you’ll create an HTML link (an `<a>` element) with a link target URL (an `@href` attribute on the `<a>` element) that says “run *read.xql* on the document with an `@xml:id` attribute that matches the value of the `id` property in the URL query string”. The new view output of the list of titles now has entries like:

```html
<ul>
  <li><a href="read?id=GH-GNCCO-18581204">Ghost Caught, A</a></li>
  <li>The Cabinet Newspaper</li>
  <li>December 4, 1858</li>
  <li>﻿The mystery of the ghost …</li>
  </ul>
<ul>
```

which matches the verb-first template we discuss above. The relevant part of *views/titles-to-html.xql* now looks like:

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

Note that we now prepend the string “?id=” to the retrieved identifier and then construct a URL in the link by prepending “read” to that augmented identifier. The character sequence `||` is the [concatenation operator](https://www.w3.org/TR/xpath-31/#id-string-concat-expr); it has the same meaning as using the `concat()` function, but in this context we find `||` easier to read. The curly braces have their usual XQuery function, which means that the value of the `@href` attributes is formed by concatenating the literal string `"read"` with the value of the `$link` variable.

If you rebuild your app and reload, your list of article titles should look something like the following excerpt:

<img width="350" alt="Screenshot 2023-12-06 at 1 43 25 PM" src="https://github.com/Pittsburgh-NEH-Institute/hoaXed/assets/6233052/a9dc4537-9635-4fc3-8dda-388d57ac2edb">

The identifier is no longer its own line because it’s been incorporated as an `@href` attribute on the `<a>` link that is wrapped around the title text. Titles are green because that’s how our CSS styles HTML `<a>` elements. The relevant parts of *resources/css/hoax.css* are:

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

The links from the list of titles point to reading views of the documents, but those views don’t exist yet. We’ll start by creating *modules/read.xql*, verify that it finds the information we need in the specified XML source file, and then create *views/read-to-html.xql* to format it as HTML output, which will look like the following:

<img width="947" alt="Screenshot 2023-12-06 at 2 08 24 PM" src="https://github.com/Pittsburgh-NEH-Institute/hoaXed/assets/6233052/a2ac7415-7dcd-49f6-a837-96816a891a8f">

Writing transformations from source XML to model and then to view requires first knowing what the view should look like, which is why we present the target output here, before describing how you will create it. In Real Life we would [wireframe](https://en.wikipedia.org/wiki/Website_wireframe) the output first, so that we could make design decisions before writing the code, and the decisions that led to the output above include the following:

* The header (project title, menu of links to major views) and footer (license information) are boilerplate that appears on all pages, and is supplied by *views/wrapper.xql*.
* The portion below the header and above the horizontal rule is the text of the article. It opens with the title and a bit of metadata (publication venue, date, word count), followed by the full text of the body, with enhancements described below.
* Mousing over the “ⓘ” after the title provides information about how to use the page. We opted for this type of interface because instructions are primarily for new users, and for experienced users who don’t need them they would squander valuable screen real estate. The mouse-over interface offers a compromise: it makes the instructions available at all times for new users, but in an economical and unobtrusive way.
* The XML source files tag references by type, and mousing over the text snippets inside green rectangles shows the reference type. This article has two “ghost” references and one “rapping” reference.
* The portion below the horizontal rule summarizes specific types of information contained in the article. It starts with a list of ghost references (there are multiple ghost-reference types in the corpus, but in this article the only one is simply “ghost”), and checking the box highlights the associated references in the body.
* The ghost references are followed by a table of place references with metadata about the places. This metadata is not part of the article XML; it is extracted by *modules/read.xql* from *data/aux_xml/places.xml* and inserted into the model. There are no person references in this article, but if there were, the reading view would present a similar table of persons.
* The boxed small text at the bottom of this portion of the page presents metadata about the original publication and the source we used to access it.

### Creating the model

The model is going to collect and return two types of information. First, it will return the full original TEI document in the TEI namespace, which will be transformed into the portion above the horizontal rule in the sample output above. Second, it will collect metadata in the model namespace that you’ll eventually format as an enhancement to the reading view, that is, into the portion below the horizontal rule. The enhancement portion of the model for “A Ghost Caught” looks like the following:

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

In most of the site we use three namespaces for three distinct purposes: the source data is in the TEI namespace, the model is in the model namespace, and the view is in the HTML namespace. Returning the full story in the TEI namespace as part of the model blurs that distinction because the model winds up with some of its content in the model namespace and some in the TEI namespace. We nonetheless find that compromise useful here because the reading view renders almost all of the TEI `<text>` and parts of the `<teiHeader>`, and we decided that transforming that wholesale, in a non-selective way, into the model namespace only to transform it again into the view in the HTML namespace would complicate the code without adding any meaningful value. More generally, the model typically selects and rearranges information from the source documents, but in this case the eventual reading text is a transformation of the entire source, without selection or rearrangement. The absence of selection and rearrangement is what justifies our insertion of the source data, in unmodified form and in the original TEI namespace, into the model we are creating.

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

We’ve divided the XQuery into sections and labeled each with a comment. Those sections are:

#### Import the function library from _modules/functions.xqm_ 

You’ll use two functions from that library, `hoax:get-place-info()` and `hoax:get-person-info()`, when you create the model later in this XQuery. As a reminder, the syntax for importing a function library specifies the mapping from namespace prefix to namespace and also provides a *location hint* with the filename of the library module.

#### Declare the usual namespaces

The `output` namespace is used to communicate to eXist-db how to serialize the output, and in this case you ask for XML (because the output of this XQuery will serve as the XML input into the XQuery that creates the view). You tell the serializer not to pretty-print the output because it isn’t intended to be read directly by a human (which is where pretty-printing is useful) and pretty-printing can sometimes introduce whitespace errors.

#### Retrieve the controller parameters from the controller

These parameters are automatically available in the controller, and to make them available to the modules that construct your models you pass them along with the following code in *controller.xql*:

```xml
<forward url="{concat($exist:controller, '/modules', $exist:path, '.xql')}">
  <add-parameter name="exist:root" value="{$exist:root}"/>
  <add-parameter name="exist:controller" value="{$exist:controller}"/>
  <add-parameter name="exist:prefix" value="{$exist:prefix}"/>
</forward>
```

The part of *modules/read.xql* that retrieves these values from the controller is:

```xquery
declare variable $exist:root as xs:string := request:get-parameter("exist:root", "xmldb:exist:///db/apps");
declare variable $exist:controller as xs:string := request:get-parameter("exist:controller", "/hoaXed");
declare variable $path-to-data as xs:string := $exist:root || $exist:controller || '/data/hoax_xml//';
```

The `request:get-parameter()` function lets you specify a default in case the value isn’t available, and you use the standard installation locations as the default values. This makes it possible to access the model directly with a URL like http\://localhost:8080/exist/apps/hoaXed/modules/read.xql, where the trailing `".xql"` tells the controller not to rewrite the URL, that is, not to pass it through the code that creates the view. Because that type of URL bypasses the controller, the controller variables are not accessible to the XQuery above, so you specify default values so that the XQuery will nonetheless find the correct resources.  Being able to return the model output before it is transformed into the view (which requires bypassing the controller, since that would automatically pipe the model into the XQuery that creates the view) can be useful for debugging purposes, since it lets you isolate the code that creates the model from the code that creates the view when you need to find the location of a coding error.

#### Retrieve query parameters

eXist-db automatically parses the query string (the part of the URL after a question mark) into name/value pairs, and this script looks for two parameters. In addition to the `id` parameter, discussed above, it also supports a `term` parameter, which, as we’ll discuss later, lets the user search for articles that contain a particular term. We won’t use the `term` parameter in this lesson; the XQuery supplies an empty sequence (`()`) as a default value, which means that, when it comes time to search for articles, the results will not be filtered by any specified term, that is, that all articles that match the `id` value will be returned. Since `id` values are unique, a search by `id` must return either one article or, if a non-existent `id` is specified, zero articles. Users who go through your interface should never submit a non-existent `id` because you create only valid links when you build the revised Titles page, but users can bypass your form and type directly into the browser address bar (or send queries directly into eXist-db in other ways), and it’s best to anticipate a possible erroneous outcome and handle it explicitly, as we discuss below.

#### Retrieve auxiliary data

As discussed above, the text of the reading view will be followed by tables of places and persons mentioned in the article, but that metadata (for example, the types, coordinates, settlement (location), and parent place (larger, containing location) of a place) is available only in an auxiliary document, and not in the article being processed. You’ll see below how your XQuery will extract the relevant information from the auxiliary *data/aux_xml/places.xml* and *data/aux_xml/people.xml* files and incorporate it into the model.

#### Transformation body

The body of the XQuery begins by retrieving the full `<TEI>` element from the article (if present) and binding it to the variable name `$article`. The `ft:query()` function in the predicate says to filter the results (the dot, as the first argument, means to apply the predicate to anything on the specified path) to keep only values that contain the `$term` as part of the content. You’ll use the `$term` parameter to control searching later, but because it is empty in this case, it performs no filtering. The second argument must nonetheless be there (as the default empty sequence) to help `ft:query()` recognize that the following map is the third argument to the function. That third argument is where a query can specify information about fields to retrieve, and this query asks for the `word-count`, `formatted-publisher`, and `formatted-date` fields. When you need to use the values you’ll specify them with `ft:field()`, but `ft:field()` works only with fields that were part of the original `ft:query()` that retrieved content from the database.

#### Fields used in the reading view

We discussed the `formatted-title` field in detail earlier. The `formatted-date` field transforms an ISO date, so that, for example, it transforms an ISO value of `1858-12-04` in the XML to the human-friendly “December 4, 1858”. It chains together (pipelines) two XPath library functions to do that: [`xs:date()`](https://www.w3.org/TR/xpath-functions-31/#constructor-functions-for-xsd-types), which causes an ISO date expressed as a string, as it is in the XML, to be recognized as the `xs:date` datatype, and [`format-date()`](https://www.w3.org/TR/xpath-functions-31/#func-format-date), which performs the formatting. The code that creates the field, which is part of *collection.xconf*, is:

```xml
<field name="formatted-date" 
  expression="descendant::tei:sourceDesc/descendant::tei:bibl/tei:date/@when
  ! xs:date(.)
  ! format-date(., '[MNn] [D], [Y]')"/>
```

The `word-count` field is defined in *collection.xconf* as:

```xml
<field
  name="word-count"
  expression="descendant::tei:body => hoax:word-count()"/>
```

which invokes the `hoax:word-count()` function that we define in *modules/functions.xqm*:

```xquery
declare function hoax:word-count($body as element(tei:body)) as xs:integer {
   count(tokenize($body))
};
```

The arity-one XPath [`tokenize()`](https://www.w3.org/TR/xpath-functions-31/#func-tokenize) function first *atomizes* its argument (throws away any markup) and then splits the plain-text result into words on sequences of whitespace.

#### If the `id` is invalid and no article is found

The code that retrieves `<TEI>` elements (that is, articles) that match the specified `id` value has a result type of `element(tei:TEI)?`, which means that it must retrieve either zero or one article. The XQuery tests that result with an `if/then/else` expression. If no article is found, the `else` clause (at the end of the XQuery) returns an `<m:no-result>` element, which the view code can turn into an explanatory, user-friendly message. If an article is found, the code in the `then` clause processes it.

#### Retrieving the TEI XML

If an article is found and retrieved, the results of the XQuery are wrapped in an `<m:result>` element, the first child of which will be a TEI document in the TEI namespace. The XQuery copies this retrieved XML into the output with the eXist-db [`util:expand()`](https://exist-db.org/exist/apps/fundocs/index.html) function, which, as the documentation explains:

> Creates an in-memory copy of the passed node set, using the specified serialization options. By default, full-text match terms will be tagged with &lt;exist:match&gt; and XIncludes will be expanded.

Had we specified a query term, it would have been tagged for subsequent highlighting or other processing, but because the value of `$term` is empty at this point, no such tagging happens. Because we also don’t specify any serialization options, the end result is that the TEI document is copied exactly as is. 

#### Auxiliary information

The remainder of the model contains auxiliary information, derived from the article in combination with the gazetteer (if any places are mentioned, as is the case with this article) and prosopography (if any persons are mentioned, which does not happen in this article). You use `ft:field()` to retrieve field information and XQuery FLWOR expressions to collect and prepare ghost references, places, and persons. If you haven’t used the XQuery `group by` instruction before you may want to read Joe Wicentowski’s [explanation of how `group by` affects the value of variables](https://gist.github.com/joewiz/e9d83632a6a056976e5b5fff7c49d6d4), since the behavior sometimes surprises new users. We’ve left a `TODO` comment in the processing of place references; this is a note to ourselves about a possible improvement that we might want to introduce. Because there are no person references in this document the model will wind up with an empty `<m:people>` element.

With the model now in place, it’s time to focus on *views/read-to-html.xql*, which will transform the model (in the model namespace) into the view (in the HTML namespace). We’ll add styling and behaviors with CSS and JavaScript later, but the first step in creating the view is transforming the model into HTML.

__


Tmp:

This should be a mostly fast forward tutorial, with some instruction when it comes to typeswitch. Since this is the first time we use it, we want to go into some depth, and then they can practice using it more on their own.

First: build the base model, enhance the fields by writing functions and defining/documenting those fields in collection.xconf. We should review development strategy and emphasize that we focus on one feature at a time, but don't go into detail with every field.

Next: build the view using typeswitch. reference XQuery for Humanists and talk about using XSLT.

Last: Add CSS and JS enhancements. Then, add links to the titles page using the view.

Topics to review: development strategies, fields

Topics to introduce: UX/UI (cursory) and typeswitch (in some depth)

