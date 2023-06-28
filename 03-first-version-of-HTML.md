## Recap: creating the model

In the [preceding section](../wiki/02-data-analysis) you wrote *modules/titles.xql*, an XQuery resource that creates a list of all article titles in the model namespace. Your output looked something like:

```xml
<m:list>
  <m:item>
    <m:title>Title of first article</m:title>
    <m:date>Date of first article<m:date>
  </m:item>
  <m:item>
    <m:title>Title of second article</m:title>
    <m:date>Date of second article<m:date>
  </m:item>
  <!-- 34 more <m:item> elements, one per article -->
</m:list>
```

## MVC and goal of this lesson

A Model-View-Controller (MVC) architecture separates finding and organizing the information (the model) from formatting it for presentation (the view). In upcoming lessons we’ll add a separate component to the app, as a separate XQuery resource, that will accept the model as input and general an HTML view of it for rendering. The controller will be responsible for receiving the request for information (when, for example, the user clicks on a link), invoking the XQuery resource that creates the appropriate model, and passing the model through one or more XQuery transformations to create and return the view as HTML. You’ve already written the XQuery that creates the model, although for the moment you’re accessing it directly, without the help of a controller.

In this section we’ll write XQuery that will transform the model (with your own custom markup in the model namespace) into the view (with HTML markup in the HTML namespace). Because we haven’t introduced the controller yet, we’ll use a single XQuery file to perform both steps, that is, to create the model and then to transform it to HTML. We’ll later separate those into two separately XQuery resources and let the controller take care of ensuring that they are able to communicate with each other.

## Using temporary folders

Creating the model and the view in the same XQuery resource is just a temporary expedient, and for that reason we don’t want to add the XQuery that creates the view directly to the *modules/titles.xql* XQuery resource that you wrote in the last lesson. What we’ll do instead is create a temporary directory, copy *titles.xql* into it, and modify that copy. This will let you practice reading your TEI source documents, selecting and transforming information from them into the model, and then transforming the model into the HTML view. Once you’ve seen how that chain of steps (called a *computational pipeline*) works, you’ll move on to implementing the same operations using a real MVC configuration.

## RESUME HERE

 will eventually need to be

- using a tmp or dev directory for testing, learning. you can also use branches! just don't keep things like that with your production code
- resources for basic HTML
- challenge section uses concatenation operator

Why develop this way? We know we want to take a modular approach with our code in the future, and often the best way to get there is to write an example of what we want and then break it apart and make modular pieces.

Code for this is in https://github.com/Pittsburgh-NEH-Institute/hoaXed/blob/03-tmp-HTML/tmp/titles-html.xql

