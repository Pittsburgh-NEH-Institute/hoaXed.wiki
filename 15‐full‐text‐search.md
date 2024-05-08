## Search overview

The interface for the _hoaXed_ project supports a combination of searching by full text (e.g., “find all articles that contain the word ‘police’”) and searching by property value (e.g., “find all articles published in _The Times_”). These types of searches can be combined. Searching by full-text or by property value is fast _regardless of the size of the collection_ because eXist-db builds quick-access lookup index files as part of the installation process. The developer controls the index files (that is, the types of searches to be supported) with configuration options in the eXist-db _collection.xconf_ index file.

## Full-text search

Full-text searching is relatively straight-forward: the developer specifies which elements should be searchable and then creates a query form that eXist-db translates into a query that uses indexed lookups. As explained in the official eXist-db documentation at [Configuring Indexes](https://exist-db.org/exist/apps/doc/indexing#idxconf)and [Full Text Index](https://exist-db.org/exist/apps/doc/lucene), including a line like:

```xml
<text qname="tei:TEI"/>
```

as a child of the `<lucene>` element in _collection.xconf_ tells eXist-db to construct a full-text index for all `<TEI>` elements, which lets us run a query to return, for example, all articles in the project (all of which have `<TEI>` root elements) that contain a particular string anywhere in their content. If we prefer to search more narrowly (for example, in the TEI `<text>` element but not the `<teiHeader>`) we can configure a full-text index only on `<text>`. eXist-db supports exact matching, fuzzy matching, substring matching, phrase matching, and other types of full-text retrieval, and we include a small informational overlay in the interface that shows a few of the options. In the image below we have moved the mouse over the “ⓘ” sign next to the text-input window, which has caused the informational overlay to appear:

<img width="679" alt="Screenshot 2024-05-08 at 1 42 26 PM" src="https://github.com/Pittsburgh-NEH-Institute/hoaXed/assets/6233052/19fb6936-0fcc-43ba-b8a7-fc36aec512d0">

## Faceted search



# Notes

Review behaviors/goals in the documentation

Link to facets and fields tutorial: https://github.com/Pittsburgh-NEH-Institute/pr-app/blob/main/pr-app-tutorials/facets-and-fields.md

Four part query mechanism in search.xql:

Q: What information can the user provide? What parameters do we accept?
A: The user can provide the following params via the search interface 
> Term: full-text search term, they can provide more than one search term using Lucene syntax
> Publisher: facet, more than one publisher allowed
> Decades: facet, constructed, more than one decade allowed
> Month-years: facet, constructed, more than one month-year allowed

Q: how do we prevent search terms that Lucene cannot process?
A: `hoax:sanitize-search-term() function returns an error when a search term includes patterns Lucene cannot handle.

Q: How do we keep the publishers and dates that have zero hits in the interface? I don't want my users to lose access to the articles that don't include their query terms (because that's useful info too!)
A: Start by running the query with no terms, to return all possible values (see $all-values variable)

Q: What should the interface return when there's an invalid search term provided?
A: use if then else statements similar to the controller here! Run the query without the term, but include the hit options.

Q: How do we provide the numbers that show potential results that are excluded by the current search terms, but might be relevant to the researcher?
A: see publisher options and date options sections

Q: How do we keep the user's "state" in their browser after they submit their query?
A: We don't keep it! It is reconstructed for them when we return the results, but not by default. Instead, we have to build this into the model and view.







