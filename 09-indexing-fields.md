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

## Using fields in this lesson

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

The `<geo>` element contains two white-space separated numerical values, and the TEI here follows 1984 World Geodetic System ([WGS84](https://gisgeography.com/wgs84-world-geodetic-system/)), where the first value is the latitude and second is the longitude. Both values are represented by *decimal degrees* (WGS84 also permits [degree/minute/second notation](https://gisgeography.com/decimal-degrees-dd-minutes-seconds-dms/)), and the number of digits to the right of the decimal point varies from 4 to 15. That variation in our data came about because we created it manually and our sources varied in their precision, and if you were to retrieve and render those values as they appear, you would wind up with a ragged layout in your table. You can improve the appearance of the table by retrieving the values and normalizing the widths, padding short values with zeroes and truncating long values, so that once you specify in your CSS that the latitude and longitude cells should be right-aligned, all values in those columns will be aligned at the decimal point because they have the same number of digits to the right.

# RESUME HERE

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