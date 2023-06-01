## Recap: What is MVC?

In the previous stage, we learned about the model-view-controller (MVC) approach to application architecture. MVC separates the information from the presentation. This allows us to transform, filter, and make calculations with the data when we construct the model, then transform the model into a presentation view. To achieve this, we already started using a namespace for the model, the `m` namespace. 

Namespaces exist to help us differentiate information. We might have the same element name in our TEI data for a paragraph (`<tei:p>`) as we do in our model (`<m:p>`) and the HTML element happens to have the same element name too (`<html:p>`). Why is it important for these elements to be differentiated? They all have the same content and they represent the same unit of information regardless of which namespace. We treat them differently in different contexts, though. You can (and we will) transform directly from TEI to HTML without bothering with the model namespace at all, but what if we wanted to provide only the first line of the first paragraph of each article in an incipit on your search results page? It would be inefficient for us to fetch the whole article for this use when what we really need is the title, the ID, and a few words. Instead, we build the model to only give us those first few words. We might create an element called `<m:incipit>`. If we want to provide the whole paragraph when the user hovers, we would want to use `<m:p>` too, probably as the parent element of `<m:incipit>`.

We understand that we want to write XQuery that transforms TEI to the model, and model to HTML. There are other transformations your edition might require. Maybe you want your XQuery to output CSV you can use in Gephy for network analysis. Right now, you know how to press “execute” to make that happen, but we need a controller file so the app can do it for us. In this session we’re going to set up a *views* directory and add our HTML transformation to it, add a controller file, and then test.
## Steps for returning to your workstation
maybe make this a separate article link?

## In VSCode …
1. Once you confirm your connection, open a shell and from the main directory of your application use `mkdir views` to create a new directory.
1. Use `cd views` to navigate into this directory. From there, you can create a new XQuery file (use .xq filetype)



# Notes
- step 1 is to create view directory and add html section
- step 2 is to add the controller file
- step 3 is to test, realize you need another path step in your view code (document-node vs a section)

Topics
- What is a controller? What is MVC?
- Use `xquery.attribute` to avoid serializing at each step (?)
- eXist-db book pg 194 "URL mapping using URL rewriting"
- Namespaces, variables, etc

- No development challenge

Code for this section
- model: https://github.com/Pittsburgh-NEH-Institute/hoaXed/tree/04-add-controller/modules
- view: https://github.com/Pittsburgh-NEH-Institute/hoaXed/tree/04-add-controller/views
- controller: https://github.com/Pittsburgh-NEH-Institute/hoaXed/blob/04-add-controller/controller.xql






