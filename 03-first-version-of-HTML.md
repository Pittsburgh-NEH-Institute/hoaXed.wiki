# Recap

In the [preceding section](../02-data-analysis) you wrote XQuery that created a list of all article titles in the model namespace. Your output looked something like:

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

- using a tmp or dev directory for testing, learning. you can also use branches! just don't keep things like that with your production code
- resources for basic HTML
- challenge section uses concatenation operator

Why develop this way? We know we want to take a modular approach with our code in the future, and often the best way to get there is to write an example of what we want and then break it apart and make modular pieces.

Code for this is in https://github.com/Pittsburgh-NEH-Institute/hoaXed/blob/03-tmp-HTML/tmp/titles-html.xql

