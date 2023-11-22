## Goals

In this stage, we begin to move from _minimum viable product_ towards a more advanced research interface. Our list of article titles provides only the article and date, but for a researcher that doesn’t take us very far. If we want to expose more information to make the archive more usable, we should think about the order of information, how it is presented, and what information we want to expose to a user. Here is a sample of the list we currently have:

<img width="506" alt="image" src="https://github.com/Pittsburgh-NEH-Institute/hoaXed/assets/22054638/fb9b406d-1f2f-4724-88cb-b62a1118e639">

And here’s a sample of the list we will create by the end of this stage:

<img width="506" alt="image" src="https://github.com/Pittsburgh-NEH-Institute/hoaXed/assets/22054638/f66fb33c-a372-4f7a-8459-beb0500cb713">

This stage improves the quality of the informtion but it is still far from complete. The goal of building this Articles page over a series of branch stages is to demonstrate the kind of iterative development all digital editions undergo. We are accustomed to seeing these products as final and authoritative research objects. In most cases, project development does reach that stage, but there are many iterations a project must go through before then, most of which a public user will never see.

To advance this Articles interface, we will add the following features:
- formatted title field
- article identifier
- publication title field
- formatted date field
- incipit field

## Why use fields?

We explored this question a bit when we introduced fields a few stages back, but in this case we want to use fields for a wider variety of reasons. First, for reasons we’ll explore below, using fields makes the information easier to reuse in other parts of the application. Second, some of the field values will become essential parts of the search feature in Stage 15. We want to build extensible parts in order to make development of future features more streamlined.

Let’s review the implementation of fields before we jump back into editing them. Remember that we write the XQuery for fields in a separate file in the root of our application directory, *collection.xconf*, which runs these queries and stores the results in memory when we build and install the application in eXist-db. This means that our development cycle is slightly different than it is when we build modules; any change to the fields in *collection.xconf* requires a rebuild using `ant` at the command line and a reinstall in the web interface of eXist-db. There’s a new command line utility for interacting with eXist-db that might make this process a little simpler, since it enables you to install an app without going through the graphical Package Manager: <https://github.com/eXist-db/xst>.

For the sake of clarity and brevity in this tutorial, we will provide step-by-step instructions on creating the formatted title field here and provide a link to the stage with the rest of the fields implemented. We highly encourage you to develop each feature iteratively, and to test the data at the model and view level, by making only one change at a time.

## Starting the development pipeline: write some XQuery

We know we want to write some XQuery that will format our titles so that definite and indefinite articles at the beginning of a title won’t interfere when we sort the titles alphabetically in a later Step. There are only three articles (“A”, “An”, and “The”) and we care about them only when they appear at the very beginning of the title. For example, “A Ghost” (just one indefinite article) should appear as “Ghost, A” and “A Ghost, a bear, or a devil” should be transformed to “Ghost, a bear, or 
a devil, A” (three indefinite articles, but we care only about the one at the very beginning of the title).

We find it helpful to describe what we want to accomplish in human language:

1. If the first word in a title matches a definite or indefinite article, then move that word to the end after a comma and capitalize the new first letter. 
1. If the first word of the title is not an article, do nothing.

### A quick aside about regular expressions

Regular expressions, or *regex*, can be used in some XPath functions that manipulate strings. Regex is a pattern-matching language that will let us describe, in a machine-actionable way, how the processing can recognize when a title begins with a definite or indefinite article. If you are not already comfortable with regex, a good place to start is the Regularexpressions.info [quickstart](https://www.regular-expressions.info/quickstart.html) page.

## Iterative XQuery development

In a *tmp* folder or using eXide, try to write XQuery that will process titles as described above. Once we’re happy with the code we’ll integrate it into the app, but we find it helpful to explore the details in a scratch XQuery file first. Here is our starting point, which constructs some helpful representative titles and, for now, returns them unchanged.

```xquery
xquery version "3.1";
let $data as element() :=
  <titles>
    <title>A ghost, a bear, or a devil</title>
    <title>The Ghost</title>
    <title>There once was a Ghost</title>
    <title>Ghost story</title>
    <title>Science: A new ghost</title>
  </titles>
for $title in $data//title
return $title
```

As reflected in the human language summary of the task we want to complete, above, we think of the task as **if** a title begins with a definite or indefinite article **then** move the article to the end after a comma and space and capitalize the new first letter or **else** do nothing. In the `return` clause of the FLWOR expression you can play around with this construction to see how it will work.

```xquery
for $title in $data//title
return 
    if (matches($title, '(The|An|A)'))
    then $title
    else "none"
```

This says “if the title matches one of the strings “The”, “An”, or “A” return the title unchanged; if it doesn’t match, return the string ‘none’”. The XPath `matches()` function takes two argument, the place where we’re searching (a title) and a regex that we’re searching for. The code correctly recognizes that “Ghost story” does not need to be modified, but it incorrectly thinks that both “There once was a Ghost” and “Science: A new ghost” do. Can you spot the reason that our regex is matching things we don’t want it to match?

“Science: A new ghost” contains an indefinite article, but it’s in the middle of the title, and we care about definite and indefinite articles only at the very beginning of a title. We can fix that by adding an anchor to our regex:

```xquery
for $title in $data//title
return 
  if (matches($title, '^(The|An|A)' ))
  then $title
  else "none"
```

The issue with “There once was a Ghost” is that although it begins with the letters “The”, it doesn’t begin with the definite article “The”. We can fix that by requiring a space character after the definite or indefinite article:

```xquery
for $title in $data//title
return 
  if (matches($title, '^(The|An|A) ' ))
  then $title
  else "none"
```

Now that we’re happy with what we’re matching it’s time to focus on the replacement:

```xquery
for $title in $data//title
return 
  if (matches($title, '^(The|An|A) ' ))
  then replace($title, '^(The|An|A) (.+)', '$2, $1' )
  else "none"
```

The regex pattern (`'^(The|An|A) (.+)'`) has two capture groups. The first (`(The|An|A`) is for the definite or indefinite article, then comes a space that we don’t capture, and then the second group (`(.+)`) captures the remainder of the title. The replacement expression (`'$2, $1'`) says to output the second capture group, then a literal comma and space character, and then the first capture group. The output of the two titles that begin with definite or indefinite articles looks like:

```
ghost, a bear, or a devil, A
Ghost, The
```

This is significantly closer to our desired output; the only lingering issue is that although the second title correctly begins with an uppercase letter, the first doesn’t. The way to fix that, in human language, is to separate the first letter of the interim result from the rest, capitalize the first letter, and stitch it back together with the unchanged remainder. We can use the XPath `substring()` function to perform the separation, the `upper-case()` function to perform the capitalization, and the `concat()` function to reunite the parts:

```xquery
for $title in $data//title
return 
  if (matches($title, '^(The|An|A) ' ))
  then replace($title, '^(The|An|A) (.+)', '$2, $1' )
    ! concat(upper-case(substring(., 1, 1)), substring(., 2))
  else "none"
```

Now that this does what we want, we can add back in the titles that do not start with a definite or indefinite article:

```xquery
for $title in $data//title
return 
  if (matches($title, '^(The|An|A) '))
  then replace($title, '^(The|An|A)( )(.+)', '$3, $1')
    ! concat(upper-case(substring(., 1, 1)), substring(., 2))
  else $title
```

We actually don’t need to use an `if/then/else` expression because the `replace()` function only changes the part of the title that the regex matches. This means that if we apply it to a title that doesn’t begin with a definite or indefinite article, the function will return the title unchanged. The final version of our function looks like:

```xquery
for $title in $data//title
return 
  replace($title, '^(The|An|A)( )(.+)', '$3, $1')
    ! concat(upper-case(substring(., 1, 1)), substring(., 2))
```

Now that we know this XQuery works and returns what we want, we can move it into a function and start to use it.

In *functions.xqm* we can add the following function declaration:

```xquery
(: Text functions :)

(:~
 : hoax:format-title() moves definite and indefinite article to 
 : the end of the title for rendering 
 : @param $title : xs:string any article title
 : @return xs:string
 :)
declare function hoax:format-title($title as xs:string) as xs:string {
  replace($title, '^(The|An|A) (.+)', '$2, $1')
    ! concat(upper-case(substring(., 1, 1)), substring(., 2))
};
```

The comments at the top provide a new subsection and describe the function signature (name, input parameters, output) and what it does. You can try out using this function from the *modules/functions.xqm* library by importing it into a scratch XQuery file (in eXide, for example) and using it from there:

```xquery
xquery version "3.1";
import module namespace hoax="http://www.obdurodon.org/hoaxed" at "/db/apps/hoaXed/modules/functions.xqm";
let $data as element() :=
  <titles>
    <title>A ghost, a bear, or a devil</title>
    <title>The Ghost</title>
    <title>There once was a Ghost</title>
    <title>Ghost story</title>
    <title>Science: A new ghost</title>
  </titles>
for $title in $data//title
return hoax:format-title($title)
```

The output should look like:

```
"Ghost, a bear, or a devil, A"
"Ghost, The"
"There once was a Ghost"
"Ghost story"
"Science: A new ghost"
```

# DJB: RESUME HERE

## Using a function in a field

Next, we want to open and edit the *collection.xconf* file in the root directory of the repository. This file is read and executed when the application is installed, so the app stores the information we put here for faster return later on. That means that we will need to build and install the app again after we make changes to this file to test. Because we are using a function we can troubleshoot without re-building the app, all we need to do is declare the field and invoke the function with a lot less troubleshooting required.

Inside the `<text qname="tei:TEI">` element in *collection.xconf* add the following code:

```xml
<!-- ==================================================== -->
<!-- Article title (field)                                -->
<!--                                                      -->
<!-- format-title() moves definite and indefinite article -->
<!--   to end, e.g., from "A Ghost" to "Ghost, A"         -->
<!-- ==================================================== -->
<field name="formatted-title" 
  expression="descendant::tei:titleStmt/tei:title 
  ! hoax:format-title(.)"/>
<!-- ==================================================== -->               
````

We add this field on the `<TEI>` element level so we get titles for every article. We add comments for developer readability. Self-documenting comments are not just good form for public work, they are gifts you give your future self when you return to a codebase to reuse or repurpose, or to fix something that breaks.

The name matches the meaning of the expression. We provide the XPath expression first, then use the simple map operator to call the function and pass the titles in as its input. This format is used throughout `collection.xconf` for two reasons: if a text has more than one title, this will format each separately, and this is more readable for future you and other developers.

Now that we’ve added the field, we should rebuild, reinstall, and check Monex to see if our field has populated data. Monex is available from the eXist-db dashboard. After launching the Monex app, we navigate to Indexes, and then find the index we want to view. In this case, you should be able to find yours here, provided you installed the app under *db/apps*: http://localhost:8080/exist/apps/monex/field.html?collection=/db/apps/hoaXed&field=formatted-title&node-name=tei:TEI

<img width="1126" alt="Screenshot 2023-11-15 at 3 41 39 PM" src="https://github.com/Pittsburgh-NEH-Institute/hoaXed/assets/22054638/030f5eac-02d7-4cf0-b15f-c4cbc37ff9e5">

## Adding our field to our model and view

With our fields constructed and ready to use, we can now update our model and view code for the titles page to use it. To do this we use a function called `ft:query()` in a predicate, which queries the specific index we built to retrieve those stored values. You can read more about querying the index at the eXist-db [Full Text Index](https://exist-db.org/exist/apps/doc/lucene#query) resource. You can find the full code with the other features in *titles.xql* in [the branch for this section](https://github.com/Pittsburgh-NEH-Institute/hoaXed/tree/12-enhanced-titles), but here’s the snippet that is relevant to this specific field.

```xquery
<m:articles>{
  for $article in $articles[ft:query(., (), map{'fields':('formatted-title')})]
  let $id as xs:string := $article/@xml:id ! string()
  let $title as xs:string := ft:field($article, "formatted-title")
  return
    <m:article>
      <m:id>{$id}</m:id>
      <m:title>{$title}</m:title>
    </m:article>
}</m:articles>
```

Now that we’re returning an element called `<m:articles>` with `<m:article>` children, we also need to update *titles-to-html.xql* so it can create the appropriate HTML elements and present them to the user. The logic for this is similar to our previous view code, as we merely changed the element names and formatted the text earlier in the pipeline. Instead of stringing together one list item, we have separate list items for each piece of information.

```xquery
<html:section>{
  for $item in $data//m:article
    let $id as xs:string := $item/m:id ! string()
    let $title as xs:string := $item/m:title ! string()
    return
      <html:ul>
        <html:li>{$title}</html:li>
        <html:li>{$id}</html:li>
      </html:ul>
}</html:section>
```

In the real code for this branch, you will also notice that date, publisher, and incipit have their own list items. We’re treating these the same way we’ve treated the titles: we parse them using XPath or a function that we call in the index and the values are stored, we then call those values using `ft:query()` in the model, and then we process the model to create simple HTML lists. In subsequent stages, we’ll continue to build on this title view to add links to the articles, and eventually this page will become a searching and filtering interface. The interim processing steps that were added in this stage lay the groundwork for our searching and filtering, but they also make available information that users will need for a “minimum viable product” right now.

## Testing the `hoax:format-title()` function

In this section, we wrote a new function to format titles. To keep our focus on the pipeline and avoid confusion, we left out the part we covered in branch 11, writing tests for functions. This important step should be part of your development journey, so we want to practice writing a test for a new function here as well, even if it’s not the main pedagogical goal of this section.

To some extent, we did some testing in our *tmp* version of the function, but we need to make this testing repeatable (and maybe even automatable!). You will recall from section 11 that we use the *tests* directory and two files, *test-suite.xq* and *test-runner.xq* which were automatically created by the eXistentializer app creation script. To write a test for the `hoax:format-title()` function, we will open the *test-suite.xq* file first.

```xquery
(: ==========
Tests for fixing definite and indefinite articles
========== :)
declare
  %test:arg('input', 'The Big Sleep')
  %test:assertEquals('Big Sleep, The')
  %test:arg('input', 'An Unusual Life')
  %test:assertEquals('Unusual Life, An')
  %test:arg('input', 'A Boring Life')
  %test:assertEquals('Boring Life, A')
  %test:arg('input', 'Andrea and Andrew')
  %test:assertEquals('Andrea and Andrew')
  %test:arg('input', 'A ghost, a bear, or a devil')
  %test:assertEquals('Ghost, a bear, or a devil, A')
  function tests:test-format-title($input as xs:string) as xs:string {
      hoax:format-title($input)
  };
```

In this test, we create arguments with inputs that test the behaviors we expect from our function, and provide assertions with our expected output. We test for all three articles at the beginning, a leading word that starts with “A” but doesn’t contain articles, and a test case with several articles in a single title. If our corpus had significantly more variation, we may introduce even more test cases.

When you write a new test, remember to save it and then open and execute *text-runner.xq*.

## Review

In this section, we wanted to expand the titles list features to include formatted titles, dates, publisher, and incipit. We covered the iterative development cycle and pipeline required to add the titles and ID. This included developing a new function, adding a new field to our index that invokes that function, and updating the model and view files to include this information. While we did not complete every step of this iterative cycle for the other features listed, we challenge you to try developing those features without looking at the branch code by following the same steps we completed here. They may not be exactly the same, and you should ask yourself if you need a function or a field while you consider the best way to approach the problem. In the next sections, we continue to build on these features as we create a reading view and XML view, which are ultimately accessed via this articles list interface as a discovery tool. 
