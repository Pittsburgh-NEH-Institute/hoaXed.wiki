# What is exploratory data analysis?

Exploratory data analysis (EDA) is the process of discovery and testing by which you can learn more about your data, discover issues, or begin noticing the patterns that will inform your research. EDA for digital editions focuses on the edition goals, so it's a crucial moment for us to reflect on what those are, if our encoding reflects those goals and questions, and whether our imagined pipeline will be effective or need to be updated.

## Project managing your goals

We can revisit our research goals and non-goals now, with those informing our edition-specific goals. It can be helpful to tie your small goals into larger goals, and then those smaller goals can be broken down into tasks. Sometimes I draw this out as a tree to illustrate the connections, helping me make sure no task I do is disconnected from the research goals. For example, if I found myself spending three hours on CSS for my “About Me” page in Stage 7, I might revisit how that connects to my research goals, and whether it’s really worth doing early in project development.

You can find the research goals, non-goals, and edition goals for the laboratory edition in the [“Research questions”](https://pittsburgh-neh-institute.github.io/Institute-Materials-2020/presentations/day01_session01_keane_research-questions.html) section of our Slides.

# Using XQuery for EDA

XQuery is a query language for XML data. Other programming and database query languages can be used, but are not as effective at dealing with structured text (and especially mixed content, where structured and unstructured text coexist).

## Namespaces

You're likely already familiar with namespaces from your XML encoding, but here's a refresher from _XQuery for Humanists_:
> Briefly put, namespaces classify XML elements and attributes as belonging to distinct markup vocabularies. In practical terms, namespaces help you to avoid ambiguity in your markup (46).

We highly recommend reading chapter 3.4, “XML Gotchas” early in your development process. While we generally use books like this for reference, the early chapters of this book are an excellent primer (or reminder) of underlying technical principles and pitfalls you might struggle with while learning XQuery.

In this tutorial, we use the following namespaces. You may notice in our commit history that some of these have changed. It can be challenging to remember and become consistent with namespaces, especially early in a project. We recommend keeping central documentation somewhere, to ensure your choices and changes are kept up to date. 

```
xquery version "3.1";
(:==========
Declare namespaces
===========:)
declare namespace hoax = "http://obdurodon.org/hoaxed";
declare namespace m = "http://www.obdurodon.org/model";
declare namespace tei = "http://www.tei-c.org/ns/1.0";
declare namespace html="http://www.w3.org/1999/xhtml";
(:==========
```
## Global Variables

(:==========
Declare global variables to path
==========:)
declare variable $exist:root as xs:string := 
    request:get-parameter("exist:root", "xmldb:exist:///db/apps");
declare variable $exist:controller as xs:string := 
    request:get-parameter("exist:controller", "/hoaXed");
declare variable $path-to-data as xs:string := 
    $exist:root || $exist:controller || '/data';
(:==========

Global variables help us construct a path to the data, navigating the tree of the database no matter whether the app is installed on our personal computers, a server, or the computer of a random user you distribute to in the future. Those variables like `$exist:root` and `$exist:controller` are predefined by eXist-db, but when we declare the variables and provide a path for them to map to, it can help us construct a path to our app's data. You can read more about this in on page 200 of Siegel and Retter's book _eXist_.

These aren't concepts you need to memorize or know well yet. The important pieces here can be summarized as such:
1. `$exist:root` defines the root directory of the database, so that no matter whose database we're in, our app will work.
1. `$exist:controller` defines the app name. In this case, it's `/hoaXed`.
1. `$path-to-data` concatenates those other variables together with the extra path step `/data`.

# Introduce FLWOR

## Retrieve data with for loop

```
xquery version "3.1";
(:==========
Declare namespaces
===========:)
declare namespace hoax = "http://obdurodon.org/hoaxed";
declare namespace m = "http://www.obdurodon.org/model";
declare namespace tei = "http://www.tei-c.org/ns/1.0";
declare namespace html="http://www.w3.org/1999/xhtml";
(:==========
Declare global variables to path
==========:)
declare variable $exist:root as xs:string := 
    request:get-parameter("exist:root", "xmldb:exist:///db/apps");
declare variable $exist:controller as xs:string := 
    request:get-parameter("exist:controller", "/hoaXed");
declare variable $path-to-data as xs:string := 
    $exist:root || $exist:controller || '/data';

(:==========
Declare variable
==========:)
declare variable $articles-coll as document-node()+ 
    := collection($path-to-data || '/hoax_xml');
declare variable $articles as element(tei:TEI)+ 
    := $articles-coll/tei:TEI;

for $article in $articles

return $article//tei:titleStmt/tei:title ! fn:string(.)
```
The for loop

then
```
(:==========
Address each article and output one list element
==========:)
<m:list>
{for $article in $articles
return $article//tei:titleStmt/tei:title ! fn:string(.)}
</m:list>
```
then
```
(:==========
Address each article, output one list element containing item elements
==========:)
<m:list>
{for $article in $articles
    return 
        <m:item>
            {$article//tei:titleStmt/tei:title ! fn:string(.)}
        </m:item>
}
</m:list>
```
then
```
(:==========
Address each article, output one list element containing item elements, which hold title and date elements
==========:)
<m:list>
{for $article in $articles
    let $title as xs:string := $article//tei:titleStmt/tei:title ! fn:string(.)
    let $year as xs:string := $article//tei:sourceDesc//tei:bibl//tei:date/@when ! fn:string()
    return 
        <m:item>
            <m:title>{$title}</m:title>
            <m:date>{$year}</m:date>
        </m:item>
}
</m:list>
```

