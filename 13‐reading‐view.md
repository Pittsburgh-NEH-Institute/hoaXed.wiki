## Recap

In Stage 12 you wrote *modules/titles.xql*, which creates the model information for your list of article titles with related bibliographic information (e.g., publication, date, etc.). Your sample model output looked like:

```xml
<m:article>
  <m:id>GH-GNCCO-18581204</m:id>
  <m:title>Ghost Caught, A</m:title>
  <m:publisher>The Cabinet Newspaper</m:publisher>
  <m:date>December 4, 1858</m:date>
  <m:incipit>﻿The mystery of the ghost …</m:incipit>
</m:article>
```

You included this information in the model because you want it to appear in the formatted list of titles that the user will see, and the article title (`<m:title>`) uses the field you created in Step 12 to move definite and indefinite articles to the end of the title. For example, the original XML of the item above gives the title as “A Ghost Caught”, but your field returns instead “Ghost Caught, A”. This modification will eventually let you produce an alphabetized list of titles that conforms to the convention of moving definite and indefinite articles to the end so that they will not affect the sorting.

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

Your goal in this step is to create a formatted reading view of each article, which means you’ll create new files for *modules/read.xql* and *views/read-to-html.xql*, as well as some new functions (in *modules/functions.xqm*) and fields (in *collection.xconf*) that will be used to construct the reading view. So that your users can get to the reading views, you’ll first add links in the Titles page that will let the user click on a title in order to navigate to and open a reading view of the associated article.

This lesson is long because it does a lot of work, so if it seems like more than you want to absorb in a single sitting, feel free to follow the hierarchy and read it in stages.

## Adding links to the Titles page

### Nouns and verbs

The act of reading an article can be described by two things: 1) what you want to do (*read*, which is a verb) and 2) what you want to do it to (*a specific article*, which is a noun). The URL that will open the reading view can put either of those items first, and it can format each of them as either a path step or a query-string. That is, your choices for how to format the URL that will launch the reading view of an article include:

<!-- Backslash to prevent automatic link creation, since these aren’t real links -->    

1. http\://path-to-app/read?id=GH-19CUK-18380120-P
1. http\://path-to-app/read/GH-19CUK-18380120-P
1. http\://path-to-app/GH-19CUK-18380120-P?action=read
1. http\://path-to-app/GH-19CUK-18380120-P/read

Because you are in control of how the *controller.xql* file will rewrite your URLs, all of the examples above could be used to point to the same location, which means that the choice of how to represent the URL does not affect the accessibility of your data or the organization of your database hierarchy. So how, then, should you decide which one to use? Each of these approaches has its own advantages and disadvantages, and we’ve decided to use the first (verb-first) version for this project, so that the path will point to the module (*read*) and the URL will end in a query string (the part after the question mark) that specifies an `id` property with a value that is unique to the article you want to read. This means that later in this lesson we’ll write a *modules/read.xql* model resource (with accompanying *views/read-to-html.xql* view resource) and configure it to use the query-string `id` parameter to identify the XML resource to format and return for reading. Before we do that, though, we’ll modify the view of the titles list (*views/titles-to-html.xql*) so that clicking on a title will navigate to the appropriate reading URL.

### Linking from a list of titles to reading views

Each of the source XML files includes a unique `@xml:id` attribute on the root element. For example, “A Ghost Caught” begins:

```xml
<TEI xmlns="http://www.tei-c.org/ns/1.0" xml:id="GH-GNCCO-18581204">
```

`@xml:id` values are *XML names*, a technical term that originally meant that they could begin only with a letter or underscore and could contain only letters, digits, and three punctuation characters: hyphen, underscore, and dot. This inventory of possible spellings—that is, the characters that are allowed and where they are allowed—is called the *lexical space* of the variable. The lexical space of XML names has been broadened over time, primarily to ensure that non-English characters could be used, but the values used in our corpus conform to the more restrictive original definition. Additionally, `@xml:id` values have a datatype of `ID`, which means that, in addition to conforming to the lexical restrictions on XML names, they must also be unique within a document. You can find more information about `@xml:id` in the W3C [xml:id Version 1.0 spec](https://www.w3.org/TR/xml-id/). Because we plan to use the `@xml:id` on the root `<TEI>` element to identify a single article in the corpus, we require that the values be unique not only within a document, but also across a collection, which goes beyond the expectation of intra-document uniqueness described in the spec. The strategy we adopted for this project is that the identifier has three main parts, separated by hyphens:

1. All identifiers begin with “GH” (for “ghost hoax”).
1. The second part represents the collection where we found the article. In the example above, “GNCCO” stands for “Gale nineteenth-century collections online”, located at [https://www.gale.com/primary-sources/nineteenth-century-collections-online](https://www.gale.com/primary-sources/nineteenth-century-collections-online).
1. The third part is usually an eight-digit date in ISO 8601 format, where the first four digits are the year, the next two are the month, and the last two  are the day of the month. (ISO is commercial and their published standards documents are expensive, but good basic summaries are freely available, in this case at the [Wikipedia ISO 8601 page](https://en.wikipedia.org/wiki/ISO_8601).) 

The date portion is intended to represent the date of publication, but because it is possible for two articles with the same publication date to appear in the same resource, we added a fourth field (a single upper-case letter) after a hyphen where needed. For example, the corpus contains values “GH-19CUK-18380120-G” and “GH-19CUK-18380120-P”. The choice of letter is arbitrary, as long as no two articles wind up with the same identifiers. In the course of developing the project we noticed a few inconsistencies in our identifiers, and in Real Life we would have edited them to resolve any discrepancies, since a truly consistent system is easier for humans to understand, and therefore helpful should we need to debug any incorrect identifiers. In this case, though, because the inconsistencies do not impinge on the functionality, we did not prioritize correcting them.

The model is the same for Stage 13 as it was for Stage 12 because you are using the same portions of the data sources, but the view will differ: instead of rendering the identifier as a separate HTML `<li>`, as you did in Stage 12, in Stage 13 you’ll create an HTML link (an `<a>` element) with a link target URL (an `@href` attribute on the `<a>` element) that says “run *read.xql* on the document with an `@xml:id` attribute that matches the value of the `id` property in the URL query string”. The new view output of the list of titles now has entries like:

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

Note that we now prepend the string “?id=” to the retrieved identifier and then construct a URL in the link by prepending “read” to that augmented identifier. The character sequence `||` is the XPath [concatenation operator](https://www.w3.org/TR/xpath-31/#id-string-concat-expr); it has the same meaning as using the `concat()` function, but in this context we find `||` easier to read. The curly braces have their usual XQuery function, which means that the value of the `@href` attributes is formed by concatenating the literal string `"read"` with the value of the `$link` variable.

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

The model is going to collect and return two types of information. First, it will return the full original TEI document in the TEI namespace, which the view code will then transform into the portion above the horizontal rule in the sample output above. Second, it will collect metadata in the model namespace that you’ll eventually format as an enhancement to the reading view, that is, into the portion below the horizontal rule. The enhancement portion of the model for “A Ghost Caught” looks like the following:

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

The information above is in the model namespace, which is consistent with our practice in most of the site, where the source data is in the TEI namespace, the model is in the model namespace, and the view is in the HTML namespace. Returning the full story in the TEI namespace as part of the model blurs that distinction because the model winds up with some of its content in the model namespace and some in the TEI namespace. We nonetheless find that compromise useful here because the reading view renders almost all of the TEI `<text>` and parts of the `<teiHeader>`, and we decided that transforming that wholesale, in a non-selective way, into the model namespace only to transform it again into the view in the HTML namespace would complicate the code without adding any meaningful value. More generally, the model typically selects and rearranges information from the source documents, but in this case the eventual reading text is a transformation of the entire source, without selection or rearrangement. The absence of selection and rearrangement is what justifies our insertion of the source data, in unmodified form and in the original TEI namespace, into the model we are creating.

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

(Gabi resume here)
#### Declare the usual namespaces

The `output` namespace is used to communicate to eXist-db how to serialize the output, and in this case you ask for XML (because the output of this XQuery will serve as the XML input into the XQuery that creates the view). You tell the serializer not to pretty-print the output because it isn’t intended to be read directly by a human (which is where pretty-printing is useful) and pretty-printing can sometimes introduce unwanted whitespace behavior.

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

The second parameter to the `request:get-parameter()` function specifies a default in case the actual first parameter value isn’t available, and you use the standard installation locations as the default values. This makes it possible to access the model directly with a URL like http\://localhost:8080/exist/apps/hoaXed/modules/read.xql, where the trailing `".xql"` tells the controller not to rewrite the URL, that is, not to pass it through the code that creates the view. Because that type of URL bypasses the controller, the controller variables are not accessible to the XQuery above, and you specify default values so that the XQuery will nonetheless find the correct resources. Being able to return the model output before it is transformed into the view requires bypassing the controller, since going through the controller would automatically pipe the model into the XQuery that creates the view. Viewing the model output before it gets to the view can be useful for debugging purposes, since it lets you isolate the code that creates the model from the code that creates the view when you need to find the location of a coding error.

#### Retrieve query parameters

eXist-db automatically parses the query string (the part of the URL after a question mark) into name/value pairs, and this script looks for two parameters. In addition to the `id` parameter, discussed above, it also supports a `term` parameter, which, as we’ll discuss later, lets the user search for articles that contain a particular term. We won’t use the `term` parameter in this lesson; the XQuery supplies an empty sequence (`()`) as a default value, which means that, when it comes time to search for articles, the results will not be filtered by any specified term, that is, that all articles that match the `id` value will be returned. Since `id` values are unique, a search by `id` must return either one article or, if a non-existent `id` is specified, zero articles. Users who go through your interface should never submit a non-existent `id` because you create only valid links when you build the revised Titles page, but users can bypass your form and type directly into the browser address bar (or send queries directly into eXist-db in other ways), and it’s best to anticipate a possible erroneous outcome and handle it explicitly, as we discuss below.

#### Retrieve auxiliary data

As discussed above, the text of the reading view will be followed by tables of places and persons mentioned in the article, but that metadata (for example, the types, coordinates, settlement (location), and parent place (larger, containing location) of a place) is available only in an auxiliary document, and not in the article being processed. You’ll see below how your XQuery will extract the relevant information from the auxiliary *data/aux_xml/places.xml* and *data/aux_xml/people.xml* files and incorporate it into the model.

#### Transformation body

The body of the XQuery begins by retrieving the full `<TEI>` element from the article (if present) and binding it to the variable name `$article`. The `ft:query()` function in the predicate says to filter the results (the dot, as the first argument, means to apply the predicate to anything on the specified path) to keep only values that contain the `$term` as part of the content. You’ll use the `$term` parameter to control searching later, but because it is empty in this case, it performs no filtering. The second argument must nonetheless be there (as the default empty sequence) to help `ft:query()` recognize that the following map is the third argument to the function. That third argument is where a query can specify information about fields to retrieve, and this query asks for the `word-count`, `formatted-publisher`, and `formatted-date` fields. When you need to use the values you’ll specify them with `ft:field()`, but `ft:field()` works only with fields that were part of the original `ft:query()` that retrieved content from the database. For more information about using fields in queries see the [Querying fields](https://exist-db.org/exist/apps/doc/lucene.xml#query-fields) section of the official eXist-db documentation.

#### Fields used in the reading view

We discussed the `formatted-title` field in detail earlier. The `formatted-date` field transforms an ISO date, so that, for example, it transforms an ISO value of `1858-12-04` in the XML into the human-friendly “December 4, 1858”. It chains together (pipelines) two XPath library functions to do that: [`xs:date()`](https://www.w3.org/TR/xpath-functions-31/#constructor-functions-for-xsd-types), which causes an ISO date expressed as a string, as it is in the XML, to be recognized as the `xs:date` datatype, and [`format-date()`](https://www.w3.org/TR/xpath-functions-31/#func-format-date), which performs the formatting. The code that creates the field, which is part of *collection.xconf*, is:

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

This code uses the XPath `id()` function, which relies on an index of uses of `@xml:id` attributes that eXist-db constructs automatically for all XML documents in the database. See the section headed “Use `fn:id` to lookup `xml:id` attributes” at the official [Tuning the database](https://exist-db.org/exist/apps/doc/tuning) documentation page for more information.

#### Retrieving the TEI XML

If an article is found and retrieved, the results of the XQuery are wrapped in an `<m:result>` element, the first child of which will be a TEI document in the TEI namespace. The XQuery copies this retrieved XML into the output with the eXist-db [`util:expand()`](https://exist-db.org/exist/apps/fundocs/index.html) function, which, as the documentation explains:

> Creates an in-memory copy of the passed node set, using the specified serialization options. By default, full-text match terms will be tagged with &lt;exist:match&gt; and XIncludes will be expanded.

Had we specified a query term, it would have been tagged for subsequent highlighting or other processing, but because the value of `$term` is empty at this point, no such tagging happens. Because we also don’t specify any serialization options, the end result is that the TEI document is copied exactly as stored in the database. 

#### Auxiliary information

The remainder of the model contains auxiliary information, derived from the article in combination with the gazetteer (if any places are mentioned, as is the case with this article) and prosopography (if any persons are mentioned, which does not happen in this article). You use `ft:field()` to retrieve field information and XQuery FLWOR expressions to collect and prepare ghost references, places, and persons. If you haven’t used the XQuery `group by` instruction before you may want to read Joe Wicentowski’s [explanation of how `group by` affects the value of variables](https://gist.github.com/joewiz/e9d83632a6a056976e5b5fff7c49d6d4), since the behavior sometimes surprises new users. We’ve left a `TODO` comment in the processing of place references; this is a note to ourselves about a possible improvement that we might want to introduce into the code should we continue the development. 

Because there are no person references in this document, the model will wind up with an empty `<m:people>` element. We could, alternatively, have instructed the model XQuery to create the `<m:people>` element only if there were persons in the article, that is, only if it would not have been empty, and to omit it entirely if there were no persons to report. There is ultimately no informational difference between an empty `<m:people>` element and omitting that element entirely if it would be empty, but whatever the choice, the view code would need to anticipate and accommodate it.

With the model now in place, it’s time to focus on *views/read-to-html.xql*, which will transform the model (in the model namespace) into the view (in the HTML namespace). We’ll add styling with CSS later, but the first step in creating the view is transforming the model into HTML.

#### Concluding comments about creating the model

The code that creates the model has several parts to it, and the way we developed it was to add one piece of functionality at a time. For example, you can begin with housekeeping tasks (namespaces, imports) and then verify that you’re able to retrieve a document by its `@xmld:id` value. You can then add the code that creates the auxiliary portion of the model, one part at a time, until you are satisfied with the behavior. Once that is working properly you can add the code that ingests and returns the original TEI XML. Finally, you can wrap that functionality in the `if / then / else` code that returns a useful message if a missing or invalid `id` parameter means that no corresponding XML source document could be found.

### Creating the view

In [Stage 8](../08-people-places-mvp) you learned about using the XQuery `typeswitch` operator to transform a model into a view recursively, that is, by transforming the children of each element, and the children of those children, etc., until every node in the model had been transformed into a corresponding node in the HTML namespace in the view. You’ll use that same strategy to create the view here, except that some of the content you’ll be transforming will be in the model namespace and other content will be in the original TEI namespace. 

#### XQuery to create the view

The XQuery in this case is long because it needs to handle every type of element that might occur in the original TEI XML, but the logic is the same as with the shorter earlier example: match a node, handle it with a local function, and then process its children. We developed the XQuery that outputs the view one element at a time, testing after each one to verify that it is creating the result you want. Be sure, though, to include the `default return local:passthru($node)` statement and the `local:passthru()` function definition from the beginning, since that will handle any node types for which you haven’t yet created specific rules. The default behavior throws away any markup and processes the children, which ensures that your transformation will touch every node in the tree, which means that you can write specific handlers for the individual node types in whatever order you’d like.

```xquery
xquery version "3.1";
(: =====
Import functions
===== :)
import module namespace hoax ="http://www.obdurodon.org/hoaxed" at "../modules/functions.xqm";

(: =====
Declare namespaces
===== :)
declare namespace tei="http://www.tei-c.org/ns/1.0";
declare namespace m="http://www.obdurodon.org/model";
declare namespace html="http://www.w3.org/1999/xhtml";
declare namespace exist="http://exist.sourceforge.net/NS/exist";

declare namespace output = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option output:method "xml";
declare option output:indent "no";

declare variable $gms as map(*) := map {
    "M" : "Male",
    "F" : "Female",
    "U" : "Unknown"
    };

declare variable $refs as map(*) := map {
    "rel": "religion",
    "or": "orientalism",
    "mis": "misinformation",
    "pub": "public",
    "just": "justice"
    };

declare variable $data as document-node() := request:get-data();

declare function local:dispatch($node as node()) as item()* {
    typeswitch($node)
        case text() return $node
        case element(m:no-result) return local:no-result($node)
        case element(m:result) return local:TEI($node)
        (:process tei:body:)
            case element(tei:bibl) return local:bibl($node)
            case element(tei:publisher) return local:publisher($node)
            case element(tei:p) return local:p($node)
            case element(tei:ab) return local:p($node)
            case element(tei:lg) return local:p($node)
            case element(tei:l) return local:l($node)
            case element(tei:opener) return local:p($node)
            case element(tei:closer) return local:closer($node)
            case element(tei:rs) return local:rs($node)
            case element(tei:q) return local:quote($node)
            case element(tei:head) return local:head($node)
            case element(tei:emph) return local:emph($node)
        case element(m:aux) return local:aux($node)
        (:process m:aux:)
            case element(m:ghost-references) return local:ghost-references($node)
            case element(m:ghost-reference) return local:ghost-reference($node)
            case element (m:places) return local:places($node)
            case element (m:place) return local:row($node)
            case element (m:place) return local:row($node)
            case element(m:people) return local:people($node)
            case element(m:person) return local:person($node)
            case element (m:name) return local:name($node)
            case element (m:job) return local:cap-cell($node)
            case element (m:role) return local:cap-cell($node)
            case element (m:gm) return local:gm($node)
            case element (m:type) return local:cap-cell($node)
            case element (m:geo) return local:geo($node)
            case element (m:parent) return local:cell($node)
            case element(m:settlement) return local:cell($node)
            case element (m:link) return ()
        case element(exist:match) return local:match($node)
        default return local:passthru($node)
};

declare function local:passthru($node as node()) as item()* {
    for $child in $node/node() return local:dispatch($child)
};

(: ==========
Function for no-result (error)
========== :)
declare function local:no-result($node as element(m:no-result)) as element(html:section){
    <html:section>
        <html:p>No such document. This shouldn’t happen if you clicked on a link in the <html:a href="search">search</html:a> results.</html:p>
    </html:section>
};

(: ==========
Functions for TEI body
========== :)
declare function local:TEI($node as element(m:result)) as element(html:section){
    <html:section class="reading">
        <html:div id="reading-title">
            <html:h2>{local:dispatch($node/descendant::tei:titleStmt/tei:title)}</html:h2>
            {if (exists(root($node)/descendant::m:ghost-references/*)) then 
            <html:div class="info">ⓘ
                <html:div class="tooltip">Hover over green outlines to see reference type</html:div>
            </html:div>
            else ()}            
        </html:div>
        <html:h3><html:cite>{root($node)/descendant::m:aux/m:publisher ! string()}</html:cite>,
        <html:span>{root($node)/descendant::m:aux/m:date ! string()} 
        ({root($node)/descendant::m:aux/m:word-count ! string()} words)</html:span></html:h3>
        {local:dispatch($node/descendant::tei:body),
        local:dispatch($node/descendant::m:aux),
        local:dispatch($node/descendant::tei:sourceDesc/descendant::tei:bibl)}
        <html:script type="text/javascript" src="resources/js/read.js"></html:script>
    </html:section>
};

declare function local:bibl($node as element(tei:bibl)) as item()* {
    if ($node/ancestor::tei:sourceDesc) then 
    <html:p class="bibl">{
        local:passthru($node),
        concat(' (', root($node)/descendant::m:word-count ,' words)')
    }</html:p>
    else if ($node/ancestor::tei:cit) then
    (' (', local:passthru($node), ')')
    else local:passthru($node)
}; 

declare function local:publisher($node as element(tei:publisher)) as element(html:cite) {
    <html:cite>{
        if ($node/@rend) then concat('(', $node/@rend, ') ') else (),
        local:passthru($node)
    }</html:cite>
};

declare function local:p($node as element()) as element(html:p) {
    <html:p>{for $child in $node/node() return local:dispatch($child)}</html:p>
};

declare function local:l($node as element(tei:l)) as item()+ {
    local:passthru($node),
    if ($node/following-sibling::tei:l) then <html:br/> else ()
};

declare function local:head($node as element(tei:head)) as element(html:p) {
    <html:p>{local:passthru($node)}</html:p>
};

declare function local:closer($node as element(tei:closer)) as element(html:p) {  
    <html:p>{local:passthru($node)}</html:p>
};

declare function local:quote($node as element(tei:q)) as element(html:q) {
    <html:q>{for $child in $node/node() return local:dispatch($child)}</html:q>
};

declare function local:emph($node as element(tei:emph)) as element(tei:emph) {
    (: Defaults to <em> which is rendered as italic; all examples in corpus
        are either rend="italic" or have no @rend attribute:)
    <html:em>{local:passthru($node)}</html:em>
};

declare function local:rs($node as element(tei:rs)) as element(html:span) {
    <html:span 
        class="{string-join(('ref', $node/@ref, hoax:create-cuuid($node/@ref)), ' ')}" 
        title="{for $ref in $node/@ref ! tokenize(.) return ($refs($ref),$ref)[1]}"
    >{for $child in$node/node() return local:dispatch($child)}</html:span>
};

declare function local:match($node as element(exist:match)) as element(html:mark) {
    <html:mark>{for $child in $node/node() return local:dispatch($child)}</html:mark>
};

(: =====
Functions for auxiliary data
===== :)
declare function local:aux($node as element(m:aux)) as element()* {
    (: Aux processing assumes that all articles have at least one ghost reference :)
    if (empty($node/*/*))
    then ()
    else (
        <html:hr/>,
        <html:section id="aux">{
            for $child in $node/(m:ghost-references, m:places, m:people) return local:dispatch($child)
        }</html:section>)
};

declare function local:ghost-references($node as element(m:ghost-references)) as element()* {
    if (exists($node/*)) then
        (<html:div id="ghost-reference-title">
            <html:h2>Ghost references</html:h2>
            <html:div class="info">ⓘ
                <html:div class="tooltip">Click on ghost reference type to highlight instances</html:div>
            </html:div>
        </html:div>,
        <html:ul>{
            for $child in $node/node() 
            order by lower-case($child)
            return local:dispatch($child)
        }</html:ul>)
    else ()
};

declare function local:ghost-reference($node as element(m:ghost-reference)) as element(html:li) {
    <html:li>
        <html:label><html:input class="ghost-reference" type="checkbox" id="{
            substring-before($node, ' (') ! hoax:create-cuuid(.)
        }"/>{local:passthru($node)}</html:label>
    </html:li>
};

declare function local:places($node as element(m:places)) as element()* {
    if (exists($node/*)) then
    (<html:h2>Place references</html:h2>,
    <html:table>
        <html:tr>
            <html:th>Place name</html:th>
            <html:th>Type</html:th>
            <html:th>Coordinates</html:th>
            <html:th>Settlement</html:th>
            <html:th>Parent place</html:th>
        </html:tr>
      {
        for $child in $node/node() 
        order by lower-case($child)
        return local:dispatch($child)}  
    </html:table>)
    else ()
};
declare function local:people($node as element(m:people)) as element()* {
    if (exists($node/*)) then
    (<html:h2>Person references</html:h2>,
    <html:table>
        <html:tr>
            <html:th>Name</html:th>
            <html:th>Job</html:th>
            <html:th>Role</html:th>
            <html:th>Gender</html:th>
        </html:tr>
      {for $child in $node/node() 
      order by lower-case($child)
      return local:dispatch($child)}  
    </html:table>)
    else ()
};

declare function local:person($node as element(m:person)) as element(tei:tr) {
    <html:tr>{for $child in $node/(node() except m:about) return local:dispatch($child)}</html:tr>
};

declare function local:row ($node as element()) as element(html:tr){
    <html:tr>{local:passthru($node)}</html:tr>
};

declare function local:cell ($node as element()) as element(html:td){
    <html:td>{
        if (exists($node/node())) 
            then local:passthru($node)
            else "(None)"
    }</html:td>
};

declare function local:cap-cell ($node as element()) as element(html:td){
    (: Capitalize first letter of content:)
    <html:td>{
        if (exists($node/node())) 
            then hoax:initial-cap($node)
            else "(None)"
    }</html:td>
};

declare function local:name ($node as element(m:name)) as element(html:td){
    (: Capitalize first letter of content:)
    <html:td>{
        if (empty($node/node())) 
        then "(None)"
        else if (exists($node/following-sibling::m:link))
            then <html:a href="{$node/following-sibling::m:link ! string()}" target="_blank">{hoax:initial-cap($node)}</html:a>
            else hoax:initial-cap($node)
    }</html:td>
};

declare function local:geo ($node as element(m:geo)) as element(html:td) {
    (: Specify precision for rounding geo value :)
    <html:td>{
        tokenize($node) ! hoax:round-geo(., 4) => string-join(' ')
    }</html:td>
};

declare function local:link ($node as element (m:name)) as element (html:td){
    <html:td>
    {if ($node/parent::m:place/m:link)
    then <html:a href='{$node/parent::m:place/m:link/string()}'>{local:passthru($node)}</html:a>
    else (local:passthru($node))}
    </html:td>
};

declare function local:gm($node as element(m:gm)) as element(html:td) {
    <html:td>{
        if (exists($node/node())) then $gms(string($node))
        else "&#xa0;"
    }</html:td>
};

local:dispatch($data)
```

#### Letting eXist-db help write your view code

How do you know what types of nodes you might need to process? The element types for the auxiliary information are easy because there aren’t many of them and you create them explicitly in the model, but how about the element types in the TEI source documents? Here is one strategy that we’ve found helpful during this type of development:

You can run the following XQuery (in eXide or in VS Code) over your corpus of articles to obtain a list of all element types that occur in the corpus:

```xquery
xquery version "3.1";
declare variable $corpus as document-node()+ := collection("/db/apps/hoaXed/data/hoax_xml");
declare variable $element_types as xs:string+ := $corpus/descendant::* ! name() => distinct-values();
for $e in $element_types
order by $e ! lower-case(.)
return $e
```

The element types returned are: `ab`, `bibl`, `body`, `cit`, `closer`, `date`, `div`, `editorialDecl`, `emph`, `encodingDesc`, `fileDesc`, `head`, `interp`, `l`, `lb`, `lg`, `name`, `normalization`, `note`, `opener`, `p`, `pb`, `persName`, `placeName`, `projectDesc`, `publicationStmt`, `publisher`, `q`, `quotation`, `quote`, `ref`, `resp`, `respStmt`, `rs`, `said`, `salute`, `seriesStmt`, `sic`, `signed`, `soCalled`, `sourceDesc`, `TEI`, `teiHeader`, `text`, `title`, `titleStmt`. You can use this list to construct your `case` statements and your `local:` functions, but XQuery can go beyond just creating the list of element types by also writing skeletal local functions for each TEI element type, with default (pass-through) behavior, and you can then edit the functions one by one as you develop your working code:

```xquery
xquery version "3.1";
declare variable $corpus as document-node()+ := collection("/db/apps/hoaXed/data/hoax_xml");
declare variable $element_types as xs:string+ := $corpus/descendant::* ! name() => distinct-values();
for $e in $element_types
order by $e ! lower-case(.)
return 
``[declare function local:`{$e}`($node as element(tei:`{$e}`)) as element(html:`{$e}`) {
    <html:`{$e}`>{local:passthru($node)}</html:`{$e}`>
};]``
```

The FLWOR above uses an XQuery *string constructor* to specify the return value as a string, interpolating the name of each element type found in the TEI corpus. You’ll find a short description of string constructors in the [documentation for the BaseX XML database](https://docs.basex.org/wiki/XQuery_3.1#String_Constructor), and a more complete discussion in the [XQuery 3.1 spec](https://www.w3.org/TR/xquery-31/#id-string-constructors). As an example, the output of the XQuery above for the TEI `<ab>` element is:

```xquery
declare function local:ab($node as element(tei:ab)) as element(html:ab) {
    <html:ab>{local:passthru($node)}</html:ab>
};
```

The `local:ab()` function transforms the TEI `<ab>` element into an HTML `<ab>` element (which is incorrect; HTML does not have an element with the name `<ab>`) and the passthru function then processes all of its children. With nothing but default handling, all of the TEI elements should emerge as HTML elements, although mostly with incorrect names because the XQuery that creates this skeletal code doesn’t know how you want to represent a TEI `<ab>` element in HTML. You can then intervene to modify the individual functions one by one, in any order, to produce the HTML markup you want in the output.

### Controlling the appearance of the view with CSS

The app uses a single *resources/css/hoax.css* stylesheet to style all pages. The principal advantage of combining all CSS rules in a single stylesheet is that the many of the rules are used on multiple pages, and because the browser caches CSS files, once it has downloaded *hoax.css* it can apply it to any page on the site without having to download it again.

The CSS rules that are most important to the reading view fall into three groups: 1) those that apply to the entire site, 2) those that style the reading output, and 3) those that style the instructions that appear when the user hovers over the “ⓘ” with the mouse. We don’t reproduce the full CSS here, but you’ll find the commented *hoax.css* resource in your repo at *resources/css/hoax.css*.

#### Styles for the entire site

The CSS rules for the entire site include styling for such HTML elements as `<q>` (quotes), `<hr>` (horizontal rule), `<a>` (links), and tables (`<table>`, `<tr>`, `<th>`, `<td>`). It also sets *custom properties* (that is, variables) for colors used elsewhere in the stylesheet. You can read about the CSS for quotes at the Mozilla Development Network [Quotes page](https://developer.mozilla.org/en-US/docs/Web/CSS/quotes).

#### Styles for the reading view

The styles for the reading view set up the page to use CSS [Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) to manage the general layout. Other settings configure the size, positioning, and decoration of the elements that make up this portion of the page.

#### Styles for hover information

The information “tooltip” appears on *hover* (that is, *mouseover*). The CSS rule for `.info > .tooltip` configures the layout and styling of the tooltip and sets its visibility to `hidden`. A rule for `.info:hover > .tooltip` changes the visibility from `hidden` to `visible`, and it also changes the [opacity](https://developer.mozilla.org/en-US/docs/Web/CSS/opacity) from `0` (completely transparent, and therefore invisible) to `1` (completely opaque. We use a CSS [animation](https://developer.mozilla.org/en-US/docs/Web/CSS/animation), configured in the rule for `.info > .tooltip`, to fade in the change in opacity. The transition is slight, so that it has the effect of making the appearance less abrupt, and therefore more graceful, without making the user wait excessively for the information to appear.

## Summary

This lesson added functionality in two places: it created working links from a list of article titles to reading views of the articles and it created those reading views themselves. New or enhanced concepts include:

1. Using information from the articles (titles, `@xml:id` values) to create a list of titles with live links to reading views of the individual articles.
1. Retrieving a query parameter (in this case the `id` value that’s part of the link to the reading view) and using it inside XQuery to select the desired XML source file.
1. Extracting metadata from auxiliary files (in this case *data/aux_xml/places.xml*) and inserting it into the model.
1. Creating a reading view of each article by transforming the full article body from TEI to HTML and augmenting it with metadata.
1. Using XQuery to create skeletal functions that help you develop the `typeswitch` code that performs the transformation to HTML.

