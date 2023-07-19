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