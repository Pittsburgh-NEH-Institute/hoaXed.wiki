[wip]
## Data visualization, mapping

This section covers the full implementation of a web-based Javascript map, created dynamically using the data in the corpus. This visualization is intended to serve as a discovery tool for articles, to convey the distribution of the corpus in London and the surrounding area, and to demonstrate how external APIs and libraries can be implemented in an eXist-db application.

Mapping, and data visualization more generally, is a great tool for communicating research outcomes as part of a digital edition, but in many cases the complexity and consideration required to make a useful and interesting map requires a great deal of technical intervention. The map in this tutorial is very much a minimum viable product, as it does not allow a user to access those articles they might discover. It also uses a contemporary street map layer rather than a historical street map. The underlying data comes from a hand-curated gazetteer, created by cross-referencing historical, geo-referenced maps, contemporary maps, and primary texts like gazetteers and street name lists. The map obscures that some of this research is creative and inferential in an effort to simply convey points relative to other points in the grid. All of this is to say: be cautious about how you visualize your research data and outcomes, especially when that data includes geographic or spatial information!

<img width="1223" alt="image" src="https://github.com/Pittsburgh-NEH-Institute/hoaXed/assets/22054638/d11822c9-1661-4ab5-8dd2-d0bc92a0a264">


## Goals

- evaluate third-party visualization tools
- use and adapt third-party documentation
- use and adapt third-party code, even in coding languages you don’t write
- create a new page in our web app to display a map using the Mapbox GL JS Javascript [custom marker tutorial](https://docs.mapbox.com/help/tutorials/custom-markers-gl-js/)

To integrate a Javascript library into an HTML page, we need a very small amount of Javascript knowledge we can get from looking things up on line as we go along. More important than Javascript knowledge, we need to know how to troubleshoot effectively, read error messages, and edit code incrementally. If you plan to code along with this stage in the tutorial, we recommend reading through the Mapbox tutorial in full first. You might also want to spend some time poking around in their documentation to become more familiar with the tool. We selected Mapbox because of their extensive public documentation and relatively low barriers to use. To create your own Mapbox maps, you will need to generate your own public API keys and hold an account with them. For the number of API calls our project generates, the service has historically been free. Tool selection when it comes to external service providers is an important aspect of project lifecycle planning, so consider carefully which resources may be best for you. If a static map will be an effective visualization tool for your data and research goals, a static map is a good way to proceed! Javascript library mapping is just one of the many options for spatial visualizations.

## Drafting the pipeline

At this stage in the project, we have a well-established pipeline for processing data. To create any new feature, we start by creating the model in *modules* to extract only the information we want to use or display to the user. Next, we create a script in the *views* directory which takes the model as its input, and creates an HTML section as its output. In some cases, this requires us to add to our *resources* directory too, to add CSS or images specific to this new page.

To make a map, we will repeat this pipeline, completing most of the development in the view phase. We need to convert the data to a new format, GeoJSON, in order to use it with the Javascript library. [GeoJSON](https://geojson.org/) is just a standardized way of encoding geographic information. To do this, we will use a function called [`xml-to-json()`](https://www.saxonica.com/html/documentation12/functions/fn/xml-to-json.html).

## Create the model

From the data, we need to get a list of places, their latitude and longitude coordinates, and the titles and IDs of any articles in which that place is referenced. This will provide all the data required to create individual points on the map with some embedded information that aids discoverability for users.

We start, as we always do, by copying in namespace and data path variables from a previous file.

```
(: =====
Declare namespaces
===== :)
declare namespace tei="http://www.tei-c.org/ns/1.0";
declare namespace m="http://www.obdurodon.org/hoax/model";

declare namespace output = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option output:method "xml";
declare option output:indent "no";

(: =====
Retrieve controller parameters
===== :)
declare variable $exist:root as xs:string := 
    request:get-parameter("exist:root", "xmldb:exist:///db/apps");
declare variable $exist:controller as xs:string := 
    request:get-parameter("exist:controller", "/hoaXed");
declare variable $path-to-data as xs:string := 
    $exist:root || $exist:controller || '/data';
    
declare variable $articles as element(tei:TEI)+ := collection($path-to-data || '/hoax_xml')/tei:TEI;
```

Next, we set up our output element and return the place names in *places.xml* so we have them available. Not every place name in the gazetteer will appear in the final output, but think of this step as a way to make sure all the data we need will be available.

```xquery
<m:geo-places>
{
  for $entry in doc($path-to-data || '/aux_xml/places.xml')/descendant::tei:place 
    let $place-name as xs:string := $entry/tei:placeName => string-join('; ')
    return
         <m:name>{$place-name}</m:name>
 }
</m:geo-places>
```

For each entry in the `tei:place` elements, let `$place-name` be a string of the `tei:placeName` element or elements, and return that string inside an element called `<m:name>`.

Now we only want the places that have been geocoded, so we can use the `where` operator to filter.

```xquery
<m:geo-places>
{
  for $entry in doc($path-to-data || '/aux_xml/places.xml')/descendant::tei:place 
    let $place-name as xs:string := $entry/tei:placeName => string-join('; ')
    let $geo :=$entry/tei:location/tei:geo
    where exists($geo)
    return
         <m:name>{$place-name}</m:name>
 }
</m:geo-places>
```

Now that we have filtered for only the places which have a `<tei:geo>` element, we can add in data from the articles where those places are referenced. We will do this with a predicate, which will help us filter which articles contain place names. Then, we will return those article IDs and titles as elements.

```xquery
<m:geo-places>
{
  for $entry in doc($path-to-data || '/aux_xml/places.xml')/descendant::tei:place 
    let $place-name as xs:string := $entry/tei:placeName => string-join('; ')
    let $geo :=$entry/tei:location/tei:geo

    let $articles as element(tei:TEI)* :=  $articles[descendant::tei:placeName]

    where exists($geo)
    return
      <m:place>
        <m:name>
        {$place-name}
        </m:name>
        <m:articles>
            {for $article in $articles
                return <m:article>{$article/@xml:id, $article/descendant::tei:titleStmt/tei:title ! string(.)}</m:article>}
        </m:articles> 
      </m:place>
 }
</m:geo-places>
```

When we run this, you might notice that the output isn’t what you may have expected. In this case, we are filtering all of the articles which contain a place name and returning them, but we aren’t filtering for the specific place we want to return. To do this, we should try to match the `xml:id` of the gazetteer entry to the `@ref` attribute on the tag in the XML. You can see an example of how this is encoded below.

![placesxml](https://github.com/Pittsburgh-NEH-Institute/hoaXed/assets/22054638/84f16828-1b9d-4e2a-ae98-2d190008b279)

Those unique IDs will allow us to match the article to the place name using another predicate. Let's change the `let` statement to include the new secondary predicate.

```xquery
let $articles as element(tei:TEI)* :=  $articles[descendant::tei:placeName
                                                   [substring-after(@ref, '#') eq $entry/@xml:id]]
```

Now instead of returning every article which contains a place name, this should only return the articles which contain the specified place name. Finally, we want to add the latitude and longitude to the model so we can use it to make a map later on. This information is stored in the index, so we can use a predicate and `ft:query()` to make it available to use. We want the predicate to be on the variable that contains the full path, so we return back to the place name `for` loop declaration to add it.

`[ft:query(., (), map{'fields':('format-lat','format-long')})]`

Above is the predicate for your reference for formatting. This is really just a predicate with a function, even though it looks more complicated! Below is the extended script. From here, we can move on to creating the view!

```xquery
<m:geo-places>
{
  for $entry in doc($path-to-data || '/aux_xml/places.xml')/descendant::tei:place[ft:query(., (), map{'fields':('format-lat','format-long')})]
    let $place-name as xs:string := $entry/tei:placeName => string-join('; ')
    let $geo :=$entry/tei:location/tei:geo
    let $articles as element(tei:TEI)* :=  $articles[descendant::tei:placeName[substring-after(@ref, '#') eq $entry/@xml:id]]
                                               
    where exists($geo)
    return
     <m:place>
        <m:name>{$place-name}</m:name>
        <m:geo>
            <m:lat>{ft:field($entry, 'format-lat')}</m:lat>
            <m:long>{ft:field($entry, 'format-long')}</m:long>
            <m:articles>{for $article in $articles
                      return <m:article>{$article/@xml:id, $article/descendant::tei:titleStmt/tei:title ! string(.)}</m:article>}
            </m:articles>
        </m:geo>
    </m:place>
}
    </m:geo-places>
```
## Create the view

In the *views* subdirectory, we create a new file called *maps-to-html.xql* and add in our usual set up declarations.

```xquery

(: Declare namespaces :)
declare namespace html="http://www.w3.org/1999/xhtml";
declare namespace hoax ="http://www.obdurodon.org/hoaxed";
declare namespace tei="http://www.tei-c.org/ns/1.0";
declare namespace m="http://www.obdurodon.org/hoax/model";
declare namespace console="http://existdb.org/xquery/console";
declare namespace xi="http://www.w3.org/2001/XInclude";

declare namespace output = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option output:method "xml";
declare option output:indent "no";

declare variable $exist:root as xs:string := request:get-parameter("exist:root", "xmldb:exist:///db/apps");
declare variable $exist:controller as xs:string := request:get-parameter("exist:controller", "/hoaXed");

declare variable $data as document-node() := request:get-data();
```

With that established, we can think about how we want to approach this problem. According to the Mapbox tutorial we want to work with, we need to add a few extra elements to our `<head>` element, we need a `<div>` with an ID value `map`, and we need a `<script>` element in our HTML which will contain all of the JS and our geodata. The geodata is going to be in JSON format. After we make the necessary additions to the head and CSS, we want to focus on that geodata. Almost everything else will be copied into the view module from the tutorial. Remember that you edit the `<head>` element in the *html-template.xql* file, rather than in the specific view module itself. You can see the example from this stage [in this file](https://github.com/Pittsburgh-NEH-Institute/hoaXed/blob/16-map-view/views/html-template.xql)

We recommend getting the map to load from the view using the sample data first, then try to render it with project data after that. It can be challenging to troubleshoot with your data if you aren’t sure why the map won’t render from the start. We’re going to “fast forward” the troubleshooting to get the sample data map to load, but we recommend going step-by-step through the Mapbox tutorial before you resume this part of the stage.

To make the implementation of this more manageable, we declare variables to contain the first part of the Javascript, the data we want to map, and the ending part of the Javascript. Then, inside the HTML section we will render to the user, we can concatenate those variables together to create a single script. Below is the full script we use to render the sample data in full.

```xquery

declare variable $js-front as xs:string := "mapboxgl.accessToken = 'pk.eyJ1IjoiZ2FiaWtlYW5lIiwiYSI6ImNqdWlzYWwxcTFlMjg0ZnBnM21kem9xZm4ifQ.CQ5LDwZO32ryoGVb-QQwCg';
const map = new mapboxgl.Map({
  container: 'map',
  style: 'mapbox://styles/mapbox/light-v10',
  center: [-96, 37.8],
  zoom: 3
});

";
declare variable $js-marker-data as xs:string := "const geojson = {
  type: 'FeatureCollection',
  features: [
    {
      type: 'Feature',
      geometry: {
        type: 'Point',
        coordinates: [-77.032, 38.913]
      },
      properties: {
        title: 'Mapbox',
        description: 'Washington, D.C.'
      }
    },
    {
      type: 'Feature',
      geometry: {
        type: 'Point',
        coordinates: [-122.414, 37.776]
      },
      properties: {
        title: 'Mapbox',
        description: 'San Francisco, California'
      }
    }
  ]
};";

declare variable $js-back as xs:string := "// add markers to map
for (const feature of geojson.features) {
  // create a HTML element for each feature
  const el = document.createElement('div');
  el.className = 'marker';

  // make a marker for each feature and add to the map
  new mapboxgl.Marker(el)
  .setLngLat(feature.geometry.coordinates)
  .setPopup(
    new mapboxgl.Popup({ offset: 25 }) // add popups
      .setHTML(
       `<h3>${feature.properties.name}</h3>
        <p>${feature.properties.appears}</p>`
      )
  )
  .addTo(map);;
};";

<html:section id="map-viz"> 

<html:div id="map"></html:div>

<html:div id="drawingPara">
    <html:script>
        {concat($js-front, $js-marker-data, $js-back)}
    </html:script>
</html:div>

</html:section>
```
In order to get the edition data into JSON, we will store the data in maps and arrays and transform it to JSON using a function. XQuery maps are a data structure of key-value pairs. A value is the data you are storing, and the key is its name. Arrays are similar to sequences, but allow for more nested information. You should read the *XQuery for Humanists* section on maps and arrays to get a better sense of how to use them, starting on page 139. Here's an example from the authors of *XQuery for Humanists* on which we will be modeling our next steps.

```xquery
let $doc :=
  <map xmlns="http://www.w3.org/2005/xpath-functions">
    <array key="workshops">
          <map>
            <array key="XQuery">
             <map>
                <string key="leader">Cliff</string>
                <string key="institution">Vanderbilt University</string>             
             </map> 
             <map>
                <string key="leader">Joe</string>
                <string key="institution">Department of State</string>            
             </map>
            </array>
          </map>
      </array>
 </map>
return fn:xml-to-json($doc) 
```
When we evaluate this simple example in eXide, our Text Output results look like this:

```xquery
{"workshops":[{"XQuery":[{"leader":"Cliff","institution":"Vanderbilt University"},{"leader":"Joe","institution":"Department of State"}]}]}
```

Once we create the maps using the XML elements, the `xml-to-json()` function will be the simplest method for transforming our structured data into a flat JSON object. Below, you can find the variable we will eventually use to fill in all of the data, but for now it just creates a spot for every place in the data, but with the same sample data as before. 

```xquery
declare variable $map as element(fn:map) := <fn:map>
    <fn:string
        key='type'>FeatureCollection</fn:string>
    <fn:array
        key='features'>
        {
            for $place in $data/descendant::m:geo-places/m:place
            return
                <fn:map>
                    <fn:string
                        key='type'>Feature</fn:string>
                    <fn:map
                        key='geometry'>
                        <fn:string
                            key='type'>Point</fn:string>
                        <fn:array
                            key='coordinates'>
                            <fn:number>-122.414</fn:number>
                            <fn:number>37.776</fn:number>             
                        </fn:array>
                    </fn:map>
                    <fn:map
                        key='properties'>
                      <fn:string
                            key='name'>San Francisco</fn:string>
                      <fn:string
                            key="appears">Appears in title</fn:string>
                    </fn:map>
                </fn:map>
        }
    </fn:array>
</fn:map>; 
```
Play around with rendering the output of this variable in your browser to get a sense of how it looks. Next, we want to convert this variable to JSON.

`declare variable $geojson as xs:string := concat('const geojson = ', xml-to-json($map), ';') ;`

This variable concatenates the Javascript variable declaration with the JSON, which has been converted using the function we referenced earlier. You can also print this output in the browser to take a look at it, but if we want to render the map, we have to replace our previous test data with the newly constructed data.

```xquery
<html:script>
        {concat($js-front, $geojson, $js-back)}
    </html:script>
```
When we save and check the output in the browser, you should see a map display with just one point on it. When you inspect the results in the browser (you can right click and inspect), you should see the same feature repeated over and over. Our next step will be to vary the data so we have many different features, instead of overlapping examples.

<img width="1307" alt="image" src="https://github.com/Pittsburgh-NEH-Institute/hoaXed/assets/22054638/f58d3156-8d37-4333-8516-81741d8ecae2">

To do this, we want to go back to the `for` loop we created to make each feature and add some `let` statements. This way, we can get information for each place and store it in its own feature map. We are adding the full variable declaration below, but it‘s important to remember to develop each step iteratively. When writing the code originally, each step required troubleshooting and testing. Adding and invoking every variable at once would have resulted in a much more complicated debugging process.

```xquery
declare variable $map as element(fn:map) := <fn:map>
    <fn:string
        key='type'>FeatureCollection</fn:string>
    <fn:array
        key='features'>
        {
            for $place in $data/descendant::m:geo-places/m:place
            let $name as xs:string := $place/m:name ! string(.)
            let $lat as xs:double := $place/descendant::m:lat ! number(.)
            let $long as xs:double := $place/descendant::m:long ! number(.)
            let $titles as xs:string* :=$place/descendant::m:article ! string(.)
            let $print-titles as xs:string := string-join($titles, ', ')
            return
                <fn:map>
                    <fn:string
                        key='type'>Feature</fn:string>
                    <fn:map
                        key='geometry'>
                        <fn:string
                            key='type'>Point</fn:string>
                        <fn:array
                            key='coordinates'>
                            <fn:number>{$long}</fn:number>
                            <fn:number>{$lat}</fn:number>             
                        </fn:array>
                    </fn:map>
                    <fn:map
                        key='properties'>
                      <fn:string
                            key='name'>{$name}</fn:string>
                      <fn:string
                            key="appears">Appears in {$print-titles}</fn:string>
                    </fn:map>
                </fn:map>
        }
    </fn:array>
</fn:map>;
```

We can change the map view focus closer to where our points are clustering by updating the `$js-front` variable as below:

```xquery
declare variable $js-front as xs:string := "mapboxgl.accessToken = 'pk.eyJ1IjoiZ2FiaWtlYW5lIiwiYSI6ImNqdWlzYWwxcTFlMjg0ZnBnM21kem9xZm4ifQ.CQ5LDwZO32ryoGVb-QQwCg';
const map = new mapboxgl.Map({
  container: 'map',
  style: 'mapbox://styles/mapbox/light-v10',
  center: [-0.131719, 51.501029],
  zoom: 12
});

";
```
With this shift, you should be able to see a more centralized view of the places mentioned in the corpus, clustering around London and the surrounding areas when you reload the page. In this case, we just selected a center point that worked, but one could calculate the point if the map needed to be even more dynamic.

If you have not followed along to build this, take a closer look at the [final view file](https://github.com/Pittsburgh-NEH-Institute/hoaXed/blob/16-map-view/views/maps-to-html.xql) for a full picture.

## Review

With any data visualization, we convey some information and obscure other information. In this map, we are obscuring the article publications and dates, but privileging their titles and their relationship to physical places as a tool for discovery and association. In the search view, we do the opposite: we obscure any information related to place and reveal information related to the title, publication, and dates.

This section covered a few new technical topics in a drive-by way. We learned enough information about them to be useful to this project, but we did not become experts on them. Put another way: we learned enough to evaluate the tools against our project goals, then we learned enough to implement those tools. If this project required longer term maintenance, part of our evaluation would include that longer term sustainability question as well.

Here is a short list of those drive-by topics: 

- Javascript and JS libraries
- external APIs
- GeoJSON
- maps and arrays

We considered a number of different options for creating a map that was interactive and could aid users in discovering spatialized connections among articles in the corpus. In the end, Mapbox won out because of its relatively small learning curve and low cost, while still maintaining its dynamic and interactive features. The lesson of this stage is not “how to use Mapbox in an eXist-db application,” but rather "how to approach tool selection and development” even when you’re less familiar with the technical skills required.





