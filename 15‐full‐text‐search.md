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







