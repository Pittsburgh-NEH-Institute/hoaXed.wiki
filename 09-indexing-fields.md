## Goals

In this lesson you’ll practice creating eXist-db fields and using them in queries.

## What are fields and why do we use them?

Fields in eXist-db make it possible to connect a transformation of data to an alternative format, so that you can operate with either the original form or the transformation. For example:

* If the `<publisher>` field of a document says “The Times”, you can create an associated field that reads “Times, The”, which you could then use to sort and display a list of publishers is a culturally expected way.
* If the `@when` attribute on a date contains a date in ISO format, such as 2023-08-29, you can create an associated human-readable field that reads “August 29, 2023”. This would let you use the ISO date for sorting in chronological order and the field for rendering the date in a culturally expected way.

You can query for field values, much as you can query for elements in your original source XML, and the query will use eXist-db indexing (if you’ve configured it to do so; see below) for fast retrieval. In the first example above, you might ask to retrieve the fields associated for each publisher, sort them, and render them in a list, and you would do that by asking for the fields instead of for the `<publisher>` elements. You can also query for original values and render associated fields. In the second example above, you can retrieve all dates (in original ISO format), sort them, and then render not the ISO dates, but the associated human-readable field values. Because fields are indexed (which happens automatically when you install an eXist-db app), you can search for documents that match a certain field value and the search will use the fast retrieval supported by eXist-db indexing.

You could, alternatively, perform the transformations described above on the fly, at query time, without using fields. For example, you could retrieve dates in ISO format, as they appear in the XML source, and transform them a human-readable form before returning a result to your users, and you could retrieve a publisher name like “The Times” and move the definite article to the end, after a comma, after retrieval, before returning the string to your users. So why use a field? The answer is that field values are created just once, during indexing, and they can then be retrieved (or used in searching) without performing any additional transformations. This detail illustrates two advantages of using fields:

* Performing a transformation once obviously requires less total computation (less total time) that performing it every time you need to render a value.
* End-users don’t see the time it takes to perform an indexing operation, but they do see how long it takes to get a result when they initiate a query. Performing the transformation during indexing time, when users won’t care about how long it takes, means that you don’t have to perform it at query time, and users will appreciate the quicker response time.

## Rendering latitude and longitude

In this lesson you’ll create a table that lists all places mentioned in your corpus, with table columns for the placename, the latitude and longitude, and, where applicable, a parent (containing) place. The beginning of the resulting table looks like:

<img width="591" alt="Screen Shot 2023-09-06 at 2 00 32 PM" src="https://github.com/Pittsburgh-NEH-Institute/hoaXed/assets/6233052/9e0fe6d8-966c-4cfb-82b4-e172c6463eb2">

The table is built from a *gazetteer* (this is the standard term for a reference list of places with additional information; the TEI calls it a *placeography*), a TEI document that contains `<place>` elements structured like the following:

```xml
<place xml:id="drumhead" type="haunted_house">
  <placeName>Drumhead</placeName>
  <location>
    <geo>55.97713888888889 -4.664861111111112</geo>
  </location>
</place>
```

The gazetteer is located at *data/aux_xml/places.xml*. The `<geo>` element contains two whitespace-separated numerical values, and the TEI follows 1984 World Geodetic System ([WGS84](https://gisgeography.com/wgs84-world-geodetic-system/)) in using the first value to represent the latitude and second to represent the longitude. Both values are expressed as *decimal degrees* (WGS84 also permits [degree/minute/second notation](https://gisgeography.com/decimal-degrees-dd-minutes-seconds-dms/)), and the number of digits to the right of the decimal point in the data for this project ranges from a low of 4 to a high of 15. That variation came about because we entered the values manually and our sources varied in their precision, and the variation means that if you were to retrieve and render those values as they appear (right-aligned, as is customary with numbers), you would wind up with a ragged layout in your table. Users expect a column of numbers to be aligned at the decimal point, and you can meet that expectation, improving the appearance of the table, by retrieving the values and normalizing the widths, padding short values with zeroes and truncating long values, so that all values will have the same number of digits to the right of the decimal point. The “correct” precision to use for geolocation depends on size of the item being located (e.g., city vs building) and on the purpose. In this lesson we standardize on five digits to the right of the decimal point, which is [accurate within approximately one meter](https://en.wikipedia.org/wiki/Decimal_degrees).

Because the `<geo>` elements in *places.xml* separate latitude (first) from longitude (second) with exactly one space character, you can isolate latitude by applying `substring-before(., ' ')` to the `<geo>` and longitude by applying `substring-after(., ' ')`. You can then use the `format-number()` function to normalize the values by truncating those with more than five digits to the right of the decimal point and right-padding those with fewer than five digits with zeroes. Because `substring-before()` and `substring-after()` evaluate to string values and `format-number()` requires that its first argument be a number, you’ll also need to use the `number()` function. The pipeline for latitude thus looks like the following (assuming that the variable `$geo` holds a `<geo>` value from *places.xml*:

```xquery
$geo ! substring-before(., ' ') ! number(.) ! format-number(., '0.00000')
```

## Using a field to format numbers

As we note above, you could perform this string surgery when you create the view, but then you would have to run the same operation each time a user requests the table of places. The data for this sample project is small enough that you might not notice the extra computation, but in a larger project it would impinge not only on how quickly the page was returned to the user, but also on the general responsiveness of your server. If, though, you create a field that holds that formatted value, it will be precomputed and stored when the app is installed, and therefore available for retrieval without having to run the pipeline above on demand.

Fields are created with `<field>` elements in the *collection.xconf* file, which is where you specify indexing rules for your app. Before proceeding with this lesson, check out the documentation on the eXist-db website for [Configuring database indexes]() and for the [Full-text index](https://exist-db.org/exist/apps/doc/lucene) (sometimes called the “Lucene full-text index”), which is the indexing resource responsible for managing fields. (Fields were introduced into eXist-db after the 2014 publication of the eXist-db book, which means that the online documentation is the most accessible and reliable information resource.) Then create the following *collection.xconf* file in the main directory of your app:

```xml
<collection xmlns="http://exist-db.org/collection-config/1.0"
    xmlns:tei="http://www.tei-c.org/ns/1.0">
    <index xmlns:xs="http://www.w3.org/2001/XMLSchema">
        <!-- Configure lucene full text index -->
        <lucene>
            <analyzer class="org.apache.lucene.analysis.standard.StandardAnalyzer"/>
            <analyzer id="ws" class="org.apache.lucene.analysis.core.WhitespaceAnalyzer"/>
            <module uri="http://www.obdurodon.org/hoaxed" prefix="hoax" at="modules/functions.xqm"/>
            <text qname="tei:place">

                <!-- ==================================================== -->
                <!-- Format number latitude                               -->
                <!--                                                      -->
                <!-- Use the format-number function to format and store   -->
                <!-- latitude                                             -->
                <!-- ==================================================== -->
                <field
                    name="format-lat"
                    expression="tei:location/tei:geo ! substring-before(. ,' ') ! hoax:round-geo(.)"
                    />
                <!-- ==================================================== -->
                <!-- Format number longitude                              -->
                <!--                                                      -->
                <!-- Use the format-number function to format and store   -->
                <!-- longitude                                            -->
                <!-- ==================================================== -->
                <field
                    name="format-long"
                    expression="tei:location/tei:geo ! substring-after(. ,' ') ! hoax:round-geo(.)"
                    />
            </text>
        </lucene>
    </index>
</collection>
```

The `<lucene>` element is where you specify the fields you want to configure. The two `<analyzer>` elements are boilerplate, which is to say that you can copy them as is. The `<module>` element makes your own user-defined functions, which you’ll write in *modules/functions.xqm*, available, and we’ll say more about that below.

The `<text>` element in *collection.xconf* is where you specify which elements you’d like to index and, in this case, which elements you’d like to enrich with fields. A `<field>` element child of `<text>` creates a field associated with the element type matched by the `@qname` value on the `<text>` element, which means that this configuration file creates two fields associated with `<place>` elements. `<field>` is an empty element with two attributes:

* `@name` is a user-specified name that will be used to refer to the field. For example, your “format-lat” field will contain the formatted latitude value, that is, the first part of the `<geo>` (before the space character) with exactly five digits to the right of the decimal point.
* `@expression` is an XPath expression that computes the field value, using the element specified by the `@qname` attribute on the `<text>` parent as the current context. 

The first `<field>` element looks like:

```xml
<field 
  name="format-lat"
  expression="tei:location/tei:geo ! substring-before(. ,' ') ! hoax:round-geo(.)"
/>
```

This says that every `<place>` element will have a field called “format-lat”. The value of that field will be computed by navigating from the specific `<place>` to all of its `<location>` children (our schema requires that there be exactly one), and then from the `<location>` to all of its `<geo>` children (also exactly one). It then takes the `<geo>` value, extracts the part before the space (the latitute), and processes it with a user-defined function in the `hoax:` namespace called `round-geo()`. That function is defined in the *modules/functions.xqm* file specified in the `<module>` element, and it performs the required normalization. Because both latitude and longitude are normalized the same way, and the only difference is whether you start with the substring before or after the space character in the `<geo>`, the shared code has been extracted to a single function that you then invoke for both fields. This approach means that if you later decide to change the precision (that is, to normalize to some number of digits other than five), you’ll be able to make the change in one place and it will apply to both latitude and longitude.

Now create *modules/functions.xqm* with the following content:

```xquery
xquery version "3.1";
(:~
 : This module provides all functions imported into modules
 : in the app, both those called directly to create models
 : and views and those used by collections.xconf to create
 : facets and fields.
 :
 : @author gab_keane
 : @version 1.0
 :)
(:==========
Import module (hoax), tei (tei), and model (m) namespaces
==========:)
module namespace hoax="http://www.obdurodon.org/hoaxed";
declare namespace m = "http://www.obdurodon.org/model";
declare namespace tei = "http://www.tei-c.org/ns/1.0";
declare namespace html="http://www.w3.org/1999/xhtml";

declare function hoax:round-geo($input as xs:string) as xs:string {
    format-number(number($input), '0.00000')

};
```

XQuery files are of two types: *main modules*, which are intended to be executed directly, and *library modules*, which are intended to be imported into other modules. So far all of the XQuery files you’ve created have been main modules, and *functions.xqm* is your first library module. Library modules must being with a module namespace declaration, which looks like a regular namespace declaration except that it begins with the keyword `module` instead of the keyword `namespace`. User-declared functions inside a module must be in a user-declared namespace, and we create a namespace called `hoax:` for that purpose. The one function you create for this lesson doesn’t use the model (`m:`), TEI (`tei:`), or HTML (`html:`) namespaces, but you’ll write other functions later that do, so you can declare all of those, as well.

Your user-declared function begins with the keywords `declare function` followed by the name of the function (including the `hoax:` namespace). Function declarations also include:

* Function parameters, that is, information about the input expected. The `round-geo()` function expects one string as its input (the string is created by the `substring-before()` or `substring-after()` functions discussed above), and the function declaration here *binds* that input to a variable called `$input` (you can call it whatever you want) and specifies (after the keyword `as`) that it must be a string (atomic types in this context use the namespace prefix `xs:`, which is predeclared in eXist-db, so you don’t need to declare it yourself).
* The `as` keyword after the parentheses specifies the type of the output, and because `format-number()` is defined as creating a string, the output is also declared as `xs:string`.

Using `as` with type specifications is technically optional in XQuery, but failing to specify input and output types is reckless. The reason you should always specify datatypes is that if you don’t include those specifications and then accidentally submit or create something of the wrong type, you might wind up with incorrect results without knowing it. The purpose of specifying datatypes is to “turn mistakes into errors”, that is, to require the XQuery processor to notify you if the input or output types are not what they should be.

The user-defined `round-geo()` function accepts the input value forwarded to it inside the `@expression` attribute on the `<field>` element, converts it from a string to a number, and then truncates or pads it to five places to the right of the decimal point. The function then returns the result as a string.

## Reindexing

Indexing rules, including the creation of fields, are part of *collection.xconf*, which lives in the main directory of your app. When you install your app using the eXist-db package manager, the installation process copies the *collection.xconf* file to a new location (the details are available in the official documentation links above) and then performs the actual indexing. Importantly, even if you are editing your files in VS Code and synchronizing automatically with your running instance of eXist-db, that only updates the copy of *collection.xconf* in your main app directory. In order to have new indexing rules take effect you must also copy your revised *collection.xconf* file to the alternative location and perform a reindexing operation. The easiest way to do that is to rebuild the app locally (by running *ant* at the command line) and then reinstall it with the package manager. 

## Checking your fields

Once you’ve created *collection.xconf* and *modules/functions.xqm*, rebuilt, and reinstalled your app (using the package manager), your fields will have been created and you’re ready to use them. You can verify that they have been created properly by launching the eXist-db Monex app, clicking on “Indexes” in the left sidebar, and then clicking on your app. When we do that we see:

<img width="934" alt="Screen Shot 2023-09-06 at 4 34 08 PM" src="https://github.com/Pittsburgh-NEH-Institute/hoaXed/assets/6233052/fc28c2d2-3722-4ac1-9d62-20b2b10b376b">

If you click on the “field” link in the right column you should see something like:

<img width="652" alt="Screen Shot 2023-09-06 at 4 36 19 PM" src="https://github.com/Pittsburgh-NEH-Institute/hoaXed/assets/6233052/70bcd70d-f283-4c53-9cee-40a6df1ceab7">

## Using fields

The last step for using fields is retrieving them during a query. If your XQuery retrieves all `<place>` elements and breaks the `<geo>` descendants into latitude and longitude you’ll get the original values and wind up with ragged output. Your query, then, needs to retrieve not the `<geo>` value, but the associated fields that you’ve already created. Because those field values were created during indexing, retrieving them is as fast as retrieving literal data from the source documents.

# RESUME HERE

The field values are logically view, but we treat them like model.

Reindexing

concepts for review:
- practicing workflows we use for troubleshooting

concepts to introduce:
- fields
- indexing
- Monex

- touch on user-defined functions but save the full explanation for the next tutorial, only write for single input where you assume the precision

mistakes we made writing this one:
- defined context for field too broadly, then too narrowly (originally all TEI documents, should have been looking only at place elements)
- used arrow operators where bang operators worked
- forgot a namespace

mistakes we didn't make but could have:
- forgetting to rebuild and reinstall after editing the index
- not checking the index in monex
- forgetting to turn on VSCode sync