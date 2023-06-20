## Recap: What is MVC?

In the previous stage, we learned about the model-view-controller (MVC) approach to application architecture. MVC separates the information from the presentation. This allows us to transform, filter, and make calculations with the data when we construct the model, then transform the model into a presentation view. To achieve this, we already started using a namespace for the model, the `m` namespace. 

Namespaces exist to help us differentiate information. We might have the same element name in our TEI data for a paragraph (`<tei:p>`) as we do in our model (`<m:p>`) and the HTML element happens to have the same element name too (`<html:p>`). Why is it important for these elements to be differentiated? They all have the same content and they represent the same unit of information regardless of which namespace. We treat them differently in different contexts, though. You can (and we will) transform directly from TEI to HTML without bothering with the model namespace at all, but what if we wanted to provide only the first line of the first paragraph of each article in an incipit on your search results page? It would be inefficient for us to fetch the whole article for this use when what we really need is the title, the ID, and a few words. Instead, we build the model to only give us those first few words. We might create an element called `<m:incipit>`. If we want to provide the whole paragraph when the user hovers, we would want to use `<m:p>` too, probably as the parent element of `<m:incipit>`.

We understand that we want to write XQuery that transforms TEI to the model, and model to HTML. There are other transformations your edition might require. Maybe you want your XQuery to output CSV you can use in Gephy for network analysis. Right now, you know how to press “execute” to make that happen, but we need a controller file so the app can do it for us. In this session we’re going to set up a *views* directory and add our HTML transformation to it, add a controller file, and then test.

## Steps for returning to your workstation and connecting to eXist-db
maybe make this a separate article link?

## In VSCode …
1. Once you confirm your connection, open a shell and from the main directory of your application. Use `mkdir views` to create a new directory.
1. Use `cd views` to navigate into this directory. From there, you can create a new XQuery file (use .xq or .xql filetype). We use the filename *titles-to-html.xql* and will continue using that naming convention.
1. Next, we want to add namespaces, so we copy them from *titles.xql*.

```
xquery version "3.1";
(:==========
Declare namespaces
===========:)
declare namespace hoax = "http://www.obdurodon.org/hoaxed";
declare namespace m = "http://www.obdurodon.org/model";
declare namespace tei = "http://www.tei-c.org/ns/1.0";
declare namespace html="http://www.w3.org/1999/xhtml";
```

4. Now we'll add the XQuery we wrote to process the output of titles.xql from the previous stage. You can find this in the 03-tmp-HTML branch in the file *titles-html.xql*.

```
<html:section>
    <html:ul>{ 
        for $item in $data/m:item
        return
            <html:li>{$item/m:title || ", " || $item/m:date}</html:li>
    }</html:ul>
</html:section>
```

So far, all we’ve done is move code from one file to another. In the previous stage, the `for` loop that creates our `<html:li>` items used a variable called `$data` that we declared in the same file. Since we aren’t declaring `$data` yet in this context, we see a warning `variable $data is not set`. Let's set the variable by adding the following after our namespaces.

```
declare variable $data as document-node() := request:get-data();
```

The function `request:get-data()` returns the content of a POST request, which is a name for a specific type of API call. We will talk about APIs shortly, but in this tutorial let's suffice to say that we need the rewritten URI passed by the controller to get the output from our model *titles.xql* file, and we want it to be a document node (rather than an XML element or a string, for example). In order for this to work, we need to write a controller file that will pass the model to the view and the view to the user.

Here’s the controller in full. We will write this to the main project repository and save the file as *controller.xql*. It is also available in the repository from the [Stage 04 branch onwards](https://github.com/Pittsburgh-NEH-Institute/hoaXed/blob/04-add-controller/controller.xql).

```
xquery version "3.1";
declare namespace html="http://www.w3.org/1999/xhtml";

declare variable $exist:root external;
declare variable $exist:prefix external;
declare variable $exist:controller external;
declare variable $exist:path external;
declare variable $exist:resource external;

declare variable $uri as xs:anyURI := request:get-uri();
declare variable $context as xs:string := request:get-context-path();
declare variable $ftcontroller as xs:string := concat($context, $exist:prefix, $exist:controller, '/');

if ($exist:resource eq '') then
    <dispatch xmlns="http://exist.sourceforge.net/NS/exist">
        <redirect url="index"/>
    </dispatch>
else
    if (not(contains($exist:resource, '.')))
    then
        <dispatch xmlns="http://exist.sourceforge.net/NS/exist">
            <forward url="{concat($exist:controller, '/modules', $exist:path, '.xql')}">
                <add-parameter name="exist:root" value="{$exist:root}"/>
                <add-parameter name="exist:controller" value="{$exist:controller}"/>
                <add-parameter name="exist:prefix" value="{$exist:prefix}"/>
            </forward>
            <view>
                (:transformation to html is different for different modules:)
                <forward url="{concat($exist:controller, '/views/', $exist:path, '-to-html.xql')}"/>
            </view>
            <cache-control cache="no"/>
        </dispatch>
    else
        <ignore xmlns="http://exist.sourceforge.net/NS/exist">
            <cache-control cache="yes"/>
        </ignore>
```



# Notes
- step 1 is to create view directory and add html section
- step 2 is to add the controller file
- step 3 is to test, realize you need another path step in your view code (document-node vs a section)

Topics
- What is a controller? What is MVC?
- Use `xquery.attribute` to avoid serializing at each step (?)
- eXist-db book pg 194 "URL mapping using URL rewriting"
- Namespaces, variables, etc

- No development challenge

Code for this section
- model: https://github.com/Pittsburgh-NEH-Institute/hoaXed/tree/04-add-controller/modules
- view: https://github.com/Pittsburgh-NEH-Institute/hoaXed/tree/04-add-controller/views
- controller: https://github.com/Pittsburgh-NEH-Institute/hoaXed/blob/04-add-controller/controller.xql






