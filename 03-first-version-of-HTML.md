## Preliminaries 

### Recap: creating the model

In the [preceding section](../wiki/02-data-analysis) you wrote *modules/titles.xql*, an XQuery _resource_ (that is, file) that creates a list of all article titles in the model namespace. Your output looked something like:

```xml
<m:list>
  <m:item>
    <m:title>Title of first article</m:title>
    <m:date>Date of first article<m:date>
  </m:item>
  <m:item>
    <m:title>Title of second article</m:title>
    <m:date>Date of second article<m:date>
  </m:item>
  <!-- 34 more <m:item> elements, one per article -->
</m:list>
```

Your accomplishments include:

1. Retrieve specific information from your TEI source documents, which are in the TEI namespace.
1. Transform the input information into output in a project-specific _model namespace_.

The next step is to transform the model representation (in the model namespace) into HTML output (in the HTML namespace). It would have been possible to transform the TEI directly to HTML, bypassing the step of creating a temporary intermediate structure in the model namespace, but for reasons explained below we decided that the intermediate step helps us organize the workflow in a way that makes it easier to understand and to develop and maintain.

### MVC and goal of this lesson

A Model-View-Controller (MVC) architecture separates finding and organizing the information (the _model_) from formatting it for presentation (the _view_). In upcoming lessons we’ll add the _controller_ to the app as a separate XQuery resource, which will be responsible for 1) receiving the request for information (when, for example, the user clicks on a link), 2) invoking the XQuery that creates the appropriate model, and then 3) passing the model through one or more XQuery transformations to create and return the view as HTML. 

You’ve already written XQuery that creates the model, although for the moment you’re accessing that XQuery directly, without the help of a controller. In this section you’ll write XQuery that will transform the model (with custom markup in the model namespace) into the view (with HTML markup in the HTML namespace). Because we haven’t introduced the controller yet, we’ll use a single XQuery file (which we’ll access directly) to perform both steps, that is, to create the model and then to transform it to HTML. We’ll later split that into two separate XQuery resources and let the controller take care of ensuring that they communicate with each other.

### Using temporary folders

Creating the model and the view in the same XQuery resource is just a temporary expedient, and for that reason we don’t want to add the XQuery that creates the view directly to the *modules/titles.xql* XQuery resource that you wrote in the last lesson. What you’ll do instead is create a temporary directory, copy *titles.xql* into it with a new name, and modify that copy. This will let you build on the code you already wrote to read your TEI source documents, selecting and transforming information from them into the model, by transforming that model into the HTML view. Once you’ve seen how that chain of steps (called a *computational pipeline*) works, you’ll move on to implementing the same operations using a real MVC configuration.

## Steps

### Getting started

1. Create a temporary directory in your repo called *tmp*. You can do this by navigating (on the command line) to the main repo directory and running `mkdir tmp`. The `mkdir` instruction means “make directory”, so the full command creates a subdirectory called *tmp* inside the current location, which is the main directory of the repo.
1. Move into that directory with `cd tmp`. The `cd` command means “change directory”, so it moves you from your current location (the main repo directory) into the *tmp* subdirectory.
1. Copy *titles.xql* into that directory with `cp ../modules/titles.xql titles-html.xql`. The `cp` command means “copy”. It takes two arguments; the first of which is a path to the file you want to copy. The second argument is a new filename, which is automatically created in the current location, that is, the *tmp* directory into which you just moved. This command, then, creates a copy of *titles.xql* in your new *tmp* directory and gives it the self-documenting name *titles-html.xql*.

You can view your copied file by opening it in an editor. You can also view it at the command line with either `cat titles-html.xql` (which scrolls the entire file from start to finish) or `less titles-html.xql` (which pages through the file one screen at a time; hit the space bar to advance one screen and the **q** key to exit and quit). Your file should look like:

```xquery
xquery version "3.1";
(:==========
Declare namespaces
===========:)
declare namespace hoax = "http://www.obdurodon.org/hoaxed";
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
Declare variables
==========:)
declare variable $articles-coll as document-node()+ 
    := collection($path-to-data || '/hoax_xml');
declare variable $articles as element(tei:TEI)+ 
    := $articles-coll/tei:TEI;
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

### Strategy

There are several ways to construct a pipeline (that is, a sequence of operations where the output of each operation serves as the input to the next operation) and for this exercise we’re going to use a variable to hold the the intermediate output. That is, instead of outputting the model (in the model namespace) directly, we’ll save it to a variable, and we’ll then transform the variable (that is, the content with model markup) to HTML for output.

### Saving intermediate output to a variable

Instead of simply creating `<m:list>` as the last step in our XQuery, so that it will serve as the output of the query, we assign it to a variable. The code that creates `<m:list>` is the same, and the only difference between the old and new code is the assignment to the variable:

```xquery
declare variable $data as element(m:list) :=
    <m:list>
        {for $article in $articles
            let $title as xs:string := $article//tei:titleStmt/tei:title ! fn:string()
            let $year as xs:string := $article//tei:sourceDesc//tei:bibl//tei:date/@when ! fn:string()
                return 
                <m:item>
                    <m:title>{$title}</m:title>
                    <m:date>{$year}</m:date>
                </m:item>
        }
    </m:list>;
```
We’ve used the name `$data` for our variable. The variable name is up to you, but you should choose something reasonably self-documenting.
At this point your XQuery is no longer valid because although it declares variables it contains no expressions that create any output. We’ll fix that in the next step.

### Transforming and model to HTML output

We can now create HTML output (in the HTML namespace) by writing a FLWOR expression that processes and transforms `$data`:

```xquery
<html:section>
    <html:ul>{ 
        for $item in $data/m:item
        return
            <html:li>{$item/m:title || ", " || $item/m:date}</html:li>
    }</html:ul>
</html:section>
```

The simple embedded FLWOR creates an HTML `<ul>` (unnumbered list) element. Inside that created list wrapper we iterate over the `<m:item>` children of `$data`, a variable name that points to the `<m:list>` wrapper element. For each `<m:item>` we create an HTML `<li>` (list item) element. Perhaps surprisingly, HTML lists may be numbered or not (e.g., bulleted), but although the numbers or bullets are rendered before each individual list item, whether the list is numbered or bulleted is encoded not on each item, but (just once) by the choice of list wrapper. That is, both numbered and bulleted lists contain `<li>` elements, and whether the list is numbered or bulleted is represented by the wrapper: `<ul>` means unnumbered (e.g., bulleted) and `<ol>` means numbered. (The “o” in `<ol>` stands for “ordered”. This isn’t a very felicitous name because all lists, whether numbered or bulleted, are ordered, but you can think of the “o” as signifying that the order is _represented explicitly_ because numbers have a natural order and bullets do not.)

Inside each created `<li>` we concatenate three things: the title of the current item, a literal comma followed by a space, and then the date of the current item. The double pipe (`||`) is the *concatenation operator*, so it means that the items on either side should be output one after another. The `<m:title>` and `<m:date>` parts are elements, and not strings, and you don’t want the markup in your output, but concatenation automatically *atomizes* (that is, removes markup from) all of its operands, and that’s what you want in this case because HTML output should not contain any markup in the model namespace.

## Discussion

### About concatenation

The concatenation operator is new with XPath 3.0. If you prefer, you can use the `concat()` function instead:

```xquery
concat($item/m:title, ", ", $item/m:date)
```

The `concat()` function takes two or more arguments (we have three) and concatenates them. You could, alternatively, use the `string-join()` function, which takes two arguments: 1) a single sequence of the items to join and 2) the _separator_ to insert between them. That version would look like:

```xquery
string-join(($item/m:title, $item/m:date), ", ")
```

Both `concat()` and `string-join()` automatically atomize the items to be joined, and therefore remove the model-namespace markup that you don’t want in your HTML output. Note that the `concat()` function requires that each of the items to be concatenated be a _separate_ argument, while `string-join()` requires that they be represented by a _single sequence_. This is why the `string-join()` version has inner parentheses, which form the items to be joined into a single sequence that can serve as that first argument.

We find the version with the `||` concatenation operator the easiest of the three to read, but all three produce the same output.

### HTML documents and HTML fragments

We declared the HTML namespace near the top of our XQuery and bound it to the prefix `html:`, which means that we are creating output in the HTML namespace. A full HTML document requires a root element called `<html>`, which must have exactly two child elements, called `<head>` and `<body>`. An HTML `<section>` would be a descendant of `<body>`. This means that what we are creating is a well-formed HTML _fragment_, but not a valid HTML _document_. We’ll see below how we add the boilerplate required to output a valid HTML document.

## Summary

### What you’ve learned

1. You’ve created a temporary directory for testing. Alternatively, you could have used a Git branch. The most important detail is that you don’t want to mix transient code in with production code, so you want to locate experimental or exploratory code in its own space.
1. You’ve created a variable as a way of piping the output of one XQuery operation into another.
1. You’ve created some basic HTML list markup, using the HTML namespace, and you’ve been introduced to the difference between HTML documents and HTML fragments.
1. You’ve learned three ways to concatenate items into a single string: the `||` concatenation operator, the `concat()` function, and the `string-join()` function.

### Final thoughts

Why do we transform TEI information to a model and then transform the model to an HTML view instead of going directly from TEI to HTML? Creating the model as an intermediate step does require more code, but it also lets us focus our attention in ways that ultimately simplify our development. Selecting the information we care about from our TEI documents and organizing that information to create the model becomes our first step, and when we develop that part of the code we don’t have to think about requirements imposed by HTML. Creating HTML is a separate step (actually, as we’ll see, two steps), and when we develop that part of the system we don’t have to think about selecting and rearranging information from our TEI source documents. The modular architecture reduces the responsibilities associated with each part of our code, and in that way helps us focus on individual small, self-contained steps.

The complete code for this stage is at <https://github.com/Pittsburgh-NEH-Institute/hoaXed/blob/03-tmp-HTML/tmp/titles-html.xql>.

