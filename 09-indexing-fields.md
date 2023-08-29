## Goals

In this lesson you’ll practice creating eXist-db fields and using them in queries.

## What are fields and why do we use them?

Fields in eXist-db make it possible to connect a transformation of data to an alternative format. For example, if the `<publisher>` field of a document says “The Times” we can create an associated field that reads “Times, The”. Similarly, if the `@when` attribute on a date contains a date in ISO format, such as 2023-08-29, we can create an associated human-readable field that reads “August 29, 2023”. Fields are commonly used in two ways:

* You can search for documents that match a certain field value and the search will use the fast retrieval supported by eXist-db indexing. For example, the title and date above would make it possible to search for documents that contain a field value of “Times, The” associated with the `<publisher>` element *even though the string “Times, The” does not appear in the document, and the same is true with respect to searching for a document that refers to “August 29, 2023” even though the actual date in the document is in ISO format.
* You can retrieve field values associated with a document. For example, if we create a human-readable date field for each publication date in a document we can retrieve those values along with the actual document contents.

You could, to be sure, perform the transformations described above on the fly without using fields. For example, you could retrieve dates as they appear in the XML source and convert them a human-readable form before returning a result to your users, and you could retrieve a publisher name like “The Times” and move the definite article to the end, after a comma, after retrieval. So why use a field? The answer is that field values are created just once, during indexing, and they can then be retrieved (or used in searching) without performing the transformation. This detail illustrates two advantages of using fields:

* Performing a transformation once obviously requires less computation (less total time) that performing it every time you need to render a value.
* End-users don’t see the time it takes to perform an indexing operation, but they do see how long it takes to get a result when they initiate a query. Performing the transformation during indexing time, when users won’t care about how long it takes, means that you don’t have to perform it at query time, and users will appreciate the quicker response time.

## Using fields in this lesson

# RESUME HERE

NB: TEI follows 1984 World Geodetic System (WGS84), where first is latitude and second is longitude.

In this lesson you’ll use an eXist-db field to create a table of places in which you’ll format longitude and latitude values to a uniform length after the decimal point. The raw longitude and latitude values in the corpus are combined in a single `<geo>` element, have anywhere from 4 to 15 digits after the decimal point, and if you were to retrieve and render those values as they appear, you would wind up with a ragged layout in your table. You could improve the appearance of the table by retrieving the values and 

Using fields and indexing
Lesson on the index by starting to write fields in collection.xconf to shorten latitude and longitude in places.xql (create collection.xconf)
NEEDED: citations/documentation for collection.xconf from online documentation
What is a lucene index?
What are fields? (include existing tutorial)
Replace module code with fields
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