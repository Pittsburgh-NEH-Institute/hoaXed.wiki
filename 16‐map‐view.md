## Data visualization, mapping

This section covers the full implementation of a web-based Javascript map, created dynamically using the data in the corpus. This visualization is intended to serve as a discovery tool for articles, to convey the distribution of the corpus in London and the surrounding area, and to demonstrate how external APIs and libraries can be implemented in an eXist-db application.

Mapping, and data visualization more generally, is a great tool for communicating research outcomes as part of a digital edition, but in many cases the complexity and consideration required to make a useful and interesting map requires a great deal of technical intervention. The map in this tutorial is very much a minimum viable product, as it does not allow a user to access those articles they might discover. It also uses a contemporary street map layer rather than a historical street map. The underlying data comes from a hand-curated gazetteer, created by cross-referencing historical, geo-referenced maps, contemporary maps, and primary texts like gazetteers and street name lists. The map obscures that some of this research is creative and inferential in an effort to simply convey points relative to other points in the grid. All of this is to say: be cautious about how you visualize your research data and outcomes, especially when that data includes geographic or spatial information!

<img width="1223" alt="image" src="https://github.com/Pittsburgh-NEH-Institute/hoaXed/assets/22054638/d11822c9-1661-4ab5-8dd2-d0bc92a0a264">


## Goals

- create a new page in our web app to display a map
- use the Mapbox GL JS Javascript [custom marker tutorial](https://docs.mapbox.com/help/tutorials/custom-markers-gl-js/)

To integrate a Javascript library into an HTML page, we need a very small amount of Javascript knowledge we can get from looking things up on line as we go along. More important than Javascript knowledge, we need to know how to troubleshoot effectively, read error messages, and edit code incrementally. If you plan to code along with this stage in the tutorial, we recommend reading through the Mapbox tutorial in full first. You might also want to spend some time poking around in their documentation to become more familiar with the tool. We selected Mapbox because of their extensive public documentation and relatively low barriers to entry. To create your own Mapbox maps, you will need to generate your own public API keys and hold an account with them. For the number of API calls our project generates, the service has historically been free. Tool selection when it comes to external service providers is an important aspect of project lifecycle planning, so consider carefully which resources may be best for you. If a static map will be an effective visualization tool for your data and research goals, a static map is a good way to proceed! Javascript library mapping is just one of the many options for spatial visualizations.

## Drafting the pipeline

At this stage in the project, we have a well-established pipeline for processing data. To create any new feature, we start by creating the model in *modules* to extract only the information we want to use or display to the user. Next, we create a script in the *views* directory which takes the model as its input, and creates an HTML section as its output. In some cases, this requires us to add to our *resources* directory too, to add CSS or images specific to this new page.

To make a map, we will repeat this pipeline, completing most of the development in the view phase. We need to convert the data to a new format, GeoJSON, in order to use it with the Javascript library. [GeoJSON](https://geojson.org/) is just a standardized way of encoding geographic information. To do this, we will use a function called [`xml-to-json()`](https://www.saxonica.com/html/documentation12/functions/fn/xml-to-json.html).

## Create the model




