[under construction]

## Goals

In this stage, we begin to move from _minimum viable product_ towards a more advanced research interface. Our list of article titles provides only the article and date, but for a researcher that doesn’t go very far. If we want to expose more information to make the archive more usable, we should think about the order of information, how it is presented, and what information we want to expose to a user. Here is a sample of the list we currently have:

<img width="506" alt="image" src="https://github.com/Pittsburgh-NEH-Institute/hoaXed/assets/22054638/fb9b406d-1f2f-4724-88cb-b62a1118e639">

And here's a sample of the list we will create by the end of this stage:

<img width="506" alt="image" src="https://github.com/Pittsburgh-NEH-Institute/hoaXed/assets/22054638/f66fb33c-a372-4f7a-8459-beb0500cb713">

This stage is still very intermediate. The goal of building this Articles page over a series of stages is to demonstrate the kind of iterative development all digital editions undergo. We are accustomed to seeing these products as final and authoritative research objects. In most cases, project development does reach that stage, but there are many iterations a project must go through before then, most of which a public user will never see.

To advance this Articles interface, we will add the following features:
- publication title field
- ID field
- formatted date field
- incipit field

## Why use fields?

We explored this question a bit when we introduced fields a few stages back, but in this case we want to use fields for a wider variety of reasons. First, it makes the information more reusable in other parts of the application. Second, it will become an essential part of the search feature in stage 15. We want to build extensible parts in order to make development of future features more streamlined.

Let's review the implementation of fields before we jump back into editing them. Remember that we write the XQuery for fields in a separate file in the root of our application directory, *collection.xconf*, which runs these queries and stores the results in memory when we build and install the application in eXist-db. This means that our development cycle is slightly different than it is when we build modules; any change to the fields in *collection.xconf* requires a rebuild using `ant` at the command line and a reinstall in the web interface of eXist-db. Here’s a new command line utility for interacting with eXist-db that might make this process a little simpler: https://github.com/eXist-db/xst

For the sake of clarity and brevity in this tutorial, we will provide step-by-step instructions on creating the formatted title field here and provide a link to the stage with the rest of the fields implemented. We highly encourage you to develop each feature iteratively, and to test the data at the model and view level, by making only one change at a time.

## Starting the development pipeline: write some XQuery

We know we want to write some XQuery that will format our titles so the most relevant information is presented first, so definite articles don’t interfere if we decide to sort alphabetically in the future. There are only three articles (“A”, “An”, and “The”) and we only care about them when they appear at the beginning of the title. For example, “A Ghost” should appear as “Ghost, A” but “A Ghost, a bear, or a devil” shouldn’t be “Ghost, bear, or devil, A, a, a” because we are only interested in alphabetizing the list, rather than the internal parts of the titles it contains. We also want this formatted title to be readable for users, and “Ghost, bear, or devil, A, a, a” is not the way a person would write a title.

This helps us give some human language to what we want to accomplish. If the first word in a title matches the articles, then move that word to the end after a comma and capitalize the new first letter. If the first word is not an article, do nothing.

### A quick aside on regular expressions

Regular expressions, or regex, are often used in XPath functions to manipulate strings. Since we are updating the formatting of these titles, we need to use regular expressions. If you are not already familiar with this, you can find guidance on using regex here: https://www.regular-expressions.info/quickstart.html

## Iterative XQuery development

In a *tmp* folder or using eXide, try to write XQuery that will accomplish this with the examples we provided above.

Here is our starting point, which constructs some helpful example titles and returns them as-is.

```xquery
xquery version "3.1";

let $data as element() :=
    <titles>
        <title>A ghost, a bear, or a devil</title>
        <title>The Ghost</title>
        <title>Ghost story</title>
        <title>Science: A new ghost</title>
    </titles>
for $title in $data//title
return    
    $title
```

As you might have noticed in our human language summary of the task we want to complete, we used an “if/then/else” statement. In the `return` portion of FLWOR, we can play around with this construction to see how it will work.

```xquery
for $title in $data//title
return 
    if (matches($title, '(The|An|A)' ))
    then $title
    else "none"
```
This yields our titles, but in place of “Ghost story” we see "none". It matched the articles, returned titles for those with an article, and returned "none" for the one without an article. Play around with the data to see how capitalization and position change the outcomes for this expression.

Next, we can try to return only those with an article as the first word of the title, leaving off “Science: A new ghost”.

```xquery
for $title in $data//title
return 
    if (matches($title, '^(The|An|A)' ))
    then $title
    else "none"
```

Now that we are matching only the items we care to change, we can start to build out the `then` structure.

```xquery
for $title in $data//title
return 
    if (matches($title, '^(The|An|A)' ))
    then replace($title, '^(The|An|A)(.+)', '$2, $1' )
    else "none"
```

Here we use `replace` and regex capture groups to isolate the article from the rest of the title and switch the order. The output has a leading space, though. We can fix that with more capture groups.

```xquery
for $title in $data//title
return 
    if (matches($title, '^(The|An|A)' ))
    then replace($title, '^(The|An|A)( )(.+)', '$3, $1' )
    else "none"
```

The results are significantly closer to our desired output. Our titles don’t yet look consistent, though, as one starts with a lowercase letter. To fix that, we can use the simple map (`!`) operator and some string surgery to make our capitalization consistent.

```xquery
for $title in $data//title
return 
    if (matches($title, '^(The|An|A)' ))
    then replace($title, '^(The|An|A)( )(.+)', '$3, $1' )
        ! concat(upper-case(substring(., 1, 1)), substring(., 2))
    else "none"
```

In human language, this says “for every title in the data, check if it has an article at the beginning. If it does, then move that article to the back. For every title that has a changed article, find it’s first letter, capitalize it, and concatenate it with the rest of the title. If it doesn’t start with an article, then return "none".”

Now that this does what we want, we can add back in the titles that do not start with an article and clean up the spaces.

```xquery
for $title in $data//title
return 
    if (matches($title, '^(The|An|A) '))
    then replace($title, '^(The|An|A)( )(.+)', '$3, $1')
        ! concat(upper-case(substring(., 1, 1)), substring(., 2)) => normalize-space()
    else normalize-space($title)
```
Now that we know this XQuery works and returns what we want, we can move it into a function and start to use it.

In *functions.xqm* we can add the following function declaration:

```
(: Text functions :)

(:~
 : hoax:format-title() moves definite and indefinite article to 
 : the end of the title for rendering 
 : @param $title : xs:string any article title
 : @return xs:string
 :)
declare function hoax:format-title($title as xs:string) as xs:string {
    if (matches($title, '^(The|An|A) '))
    then replace($title, '^(The|An|A)( )(.+)', '$3, $1')
        ! concat(upper-case(substring(., 1, 1)), substring(., 2)) => normalize-space()
    else normalize-space($title)
};
```

The comments at the top provide a new subsection and describe the functions purpose, parameters, and output. We can test invoking this function in our *tmp* file, just remember that you'll need to add the declare and import the module namespace to that file.

## Using a function in a field

Next, we want to open and edit the *collection.xconf* file in the root directory of the repository. This file is read and executed when the application is installed, so the app stores the information we put here for faster return later on. That means that we will need to build and install the app again after we make changes to this file to test. Because we are using a function we can troubleshoot without re-building the app, all we need to do is declare the field and invoke the function with a lot less troubleshooting required.

Inside the `<text qname="tei:TEI">` element in *collection.xconf* add the following code:
```
<!-- ==================================================== -->
                <!-- Article title (field)                                -->
                <!--                                                      -->
                <!-- format-title() moves definite and indefinite article -->
                <!--   to end, e.g., from "A Ghost" to "Ghost, A"         -->
                <!-- ==================================================== -->
                <field 
                    name="formatted-title" 
                    expression="descendant::tei:titleStmt/tei:title 
                        ! hoax:format-title(.)"/>
                <!-- ==================================================== -->
                
````
We add this field on the `TEI` element level so we get titles for every article. We add comments for developer readability. Self-documenting comments are not just good form for public work, they are gifts you give your future self when you return to a codebase to reuse or repurpose, or to fix something that breaks.

The name matches the meaning of the expression. We provide the XPath expression first, then use the simple map operator to call the function and pass the titles in as its input. This format is used throughout `collection.xconf` for two reasons: if a text has more than one title, this will format each separately, and this is more readable for future you and other developers.

Now that we've added the field, we should rebuild, reinstall, and check Monex to see if our field has populated data. Monex is available from the eXist-db dashboard. After that, we navigate to Indexes, and then find the index we want to look at. In this case, you should be able to find yours here, provided you installed the app under *db/apps*: http://localhost:8080/exist/apps/monex/field.html?collection=/db/apps/hoaXed&field=formatted-title&node-name=tei:TEI

<img width="1126" alt="Screenshot 2023-11-15 at 3 41 39 PM" src="https://github.com/Pittsburgh-NEH-Institute/hoaXed/assets/22054638/030f5eac-02d7-4cf0-b15f-c4cbc37ff9e5">

## Adding our field to our model and view

With our fields constructed and ready to use, we can now update our model and view code for the titles page to use it. To do this we use a function called `ft:query` in a predicate. You can find the full code for this section in *titles.xql* in the branch for this section, but here's the snippet that is relevant to this section.

```
<m:articles>
{for $article in $articles[ft:query(., (), map{'fields':('formatted-title')})]
            let $id as xs:string := 
                $article/@xml:id ! string()
            let $title as xs:string := 
                ft:field($article, "formatted-title")
return
            <m:article>
                <m:id>{$id}</m:id>
                <m:title>{$title}</m:title>
            </m:article>
}</m:articles>
```




# Notes
12. Enhanced articles list

Add publication title, id, date (formatted), and incipit using fields

Goal: add more information to the articles list to begin developing other features and enhance the existing list experience

Using our pipeline:

Identify and isolate the information you need to include - only develop the format title field in the tutorial, fast forward the rest of them

Decide whether this information should live in a field (I will use this again, and I may want to use it for filtering or sorting in the future, etc).

Begin writing fields, considering the smallest context you want to consider for fetching this info. (should this live on the article level? the paragraph level? the metadata level?)

Use tmp files for testing results along the way. Remember to build, install, and check monex as you develop each field.

Add the function hoax:format-title() and write the test for it.

Paste the other fields, then begin fetching these in the titles.xql module using ft:query()

Change titles-to-html.xql to create individual `<ul>` elements for each article.

Challenge: filter the results, format the HTML output in a more useful way

Think about what features "gatekeep" other features for a user-- it's great to see the titles listed this way, but what if I only care about reading the text? where do we go from there?

