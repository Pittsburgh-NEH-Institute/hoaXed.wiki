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

