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

You also wrote a temporary *views/titles-to-html.xql* file that transforms the model (in the model namespace) into HTML (in the HTML namespace). To simplify the task you transformed the model information into an HTML list, which looks like:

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

Your goal in this Step is to create a formatted reading view of each article, which means you’ll create new files for *modules/read.xql* and *views/read-to-html.xql*. So that your users can get to the reading views, though, you’ll first add links to the Titles page.

## Nouns and verbs

Reading an article can be described by what you want to do (read, which is a verb) and what you want to do it to (a specific article, which is a noun). That is, your choices for how to format the URL that will launch the reading view of an article include:

1. http://path-to-app/read?id=GH-19CUK-18380120-P
2. http://path-to-app/GH-19CUK-18380120-P/read

Each of these approaches has merit and we’ve decided on the first version for this project, so that the link will point to the module (*read*) and the URL will end in a query string (the part after the question mark) that specifies an `id` property with a value that is unique to the article you want to read. Now that we know the structure we want for our link URL, the next step is to modify the view of the titles list so that clicking on a title will navigate to the appropriate link.

# DJB: RESUME HERE

## Linking from titles to reading views

Each of the source XML files includes a unique `@xml:id` attribute on the root element. For example, “A ghost caught” begins:

```xml
<TEI xmlns="http://www.tei-c.org/ns/1.0" xml:id="GH-GNCCO-18581204">
```

`@xml:id` values must begin with a letter and can contain only letters, digits, and three punctuation characters: hyphen, underscore, and dot. Because we plan to use the `@xml:id` on the root `<TEI>` element to identify a unique article in the corpus, these values must be unique, but otherwise we can use any values we want that conform to the restrictions on character makeup. The strategy we adopted here is that the identifier has three parts, separated by hyphens:

1. All identifiers begin with “GH” (for “ghost hoax”).
1. The second part identifies the collection where the article was found. In the example above, “GNCCO” stands for [https://www.gale.com/primary-sources/nineteenth-century-collections-online](https://www.gale.com/primary-sources/nineteenth-century-collections-online).
1. The third part is an eight-digit date in ISO 8601 format, where the first four digits are the year, the next two are the month, and the last two  are the day of the month. (ISO is commercial and expensive, but good basic summaries are freely available, e.g., at [Wikipedia](https://www.iso.org/iso-8601-date-and-time-format.html).)

Because it is possible for two articles with the same publication date to appear in the same resource, we added a fourth field (a single upper-case letter) after a hyphen where needed. For example, the corpus contains values “GH-19CUK-18380120-G” and “GH-19CUK-18380120-P”. The choice of letter is ultimately arbitrary, as long as no two articles wind up with the same identifiers. We noticed a few inconsistencies in our identifiers, and in Real Life we would have edited them to make our use of the system more convenient, but since the inconsistencies don’t affect the functionality, we did not prioritize correcting them.

The model is the same for Stage 13 as it was for Stage 12, but instead of rendering the identifier as a separate HTML `<li>`, we create an HTML link (an `<a>` element) with a link target URL that says “run *read.xql*, passing the identifier as the value of the `id` property”. The new view output of the list of titles now has entries like:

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

Note that we now prepend the string “?id=” to the retrieved identifier (line 4) and then construct a URL in the link by prepending “read” to that augmented identifier (line 13). The `||` in line 3 is the [concatenation operator](https://www.w3.org/TR/xpath-31/#id-string-concat-expr). The curly braces in line 13 are part of an [attribute value template]()

## Taking stock

__


Tmp:

This should be a mostly fast forward tutorial, with some instruction when it comes to typeswitch. Since this is the first time we use it, we want to go into some depth, and then they can practice using it more on their own.

First: build the base model, enhance the fields by writing functions and defining/documenting those fields in collection.xconf. We should review development strategy and emphasize that we focus on one feature at a time, but don't go into detail with every field.

Next: build the view using typeswitch. reference XQuery for Humanists and talk about using XSLT.

Last: Add CSS and JS enhancements. Then, add links to the titles page using the view.

Topics to review: development strategies, fields

Topics to introduce: UX/UI (cursory) and typeswitch (in some depth)

