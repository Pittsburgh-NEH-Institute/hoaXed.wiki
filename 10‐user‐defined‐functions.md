## Goals

This section expands on user-defined functions introduced in stage 9 ([09 indexing fields](wiki/09-indexing-fields)). As we mention there, function libraries offer hundreds of functions, but for your research-oriented edition you may find that you require custom or specific functions which are not offered by a library. In most cases, you will find you develop a function while writing a module, to solve a unique problem you come across. Knowing how to declare and use that function in a separate module that is available to your entire application, not just in the specific feature you’re developing then, will help you process data consistently. Centralized function libraries can help project teams avoid duplicative work as well.

In this section, we will refactor the `hoax:round-geo()` function from the previous stage to account for its _arity_, or the number or type of possible arguments the function can take. We recommend reading _XQuery for Humanists_ section 6.2. “Writing your own functions” (page 114) alongside this tutorial.

## What is a user-defined function?

A user-defined function is an XPath and/or XQuery expression that you have given a name. Like all functions, it takes input and provides output. As part of the process of giving it a name, you also define what the possible inputs are and what the possible outputs are. We have been doing this in our XQuery expressions already, by giving them strong types. This may also look familiar from the typeswitch expressions from stage eight, where we defined the functions locally rather than in a separate module. The function below is from the previous stage, and we can identify each part and how it defines name, input, output, and expression below.


```xquery
declare function hoax:round-geo($input as xs:string) as xs:string {
    format-number(number($input), '0.00000')

};
```

`declare function` is pretty idiomatic, these are reserved words in XQuery that tell the processor you’re about to declare a function. Next we provide the name of the function, which has two parts: `hoax:` is our local namespace for the project and `round-geo` describes to the reader (not the computer) what the function will do. It would be just as effective to call the function `truncate-geo` or `shorten-geo` for our purposes. To the computer, it works the same no matter what the name is. Next we define the input. Our function has one input, and we’re calling that variable `$input` and saying it will be exactly one _xs:string_. The name we use for the variable also doesn’t matter to the computer. If we were processing more than one input though, we’d use different variable names for each one. The input is defined inside parentheses because this is how the function will be invoked when it is used. After we define the variables and types for the input, we close the parentheses and define the output. In our case, our function will evaluate to a single string.

With this done, we move on to the XQuery and/or XPath expression inside curly braces. In our case, this is a set of nested XPath functions. From the inside out, we use `number()` to convert our `$input` string to a number. Then, we use `format-number()` which takes two arguments, a number and a pattern. The output of `number()` is the first input for `format-number()` because we nested the functions, and we define the second argument as a number pattern that has five decimal points. We had to look up which pattern we needed when we decided to use this function, and it took some trial and error to get the right one, so do not be afraid to Look Stuff Up! Because `format-number()` returns a string and our expected output is a string, we don’t need to include any other code in our function.

This works well if you’ve decided that every single place you want to use the latitude and longitude in your edition should look the same. This function can only output numbers that have five decimal places, which doesn’t give you or other developers on your team much choice. For our project, we know we want to default to five decimal places for display, but what if we want to format to 10 decimal places when we calculate distances between points in some future iteration of the project? If that’s a possiblity for my roadmap, isn’t it less work to make my function more extensible now?

## Improving on our function

Above, we explain how functions are named expressions that have defined inputs and outputs. This is true, but the name is not the only thing mapped to a function that defines it; it is also defined by its _arity_, or the number of inputs it takes. These inputs are called _arguments_ or _parameters_, which can be helpfully distinctive terms, as an argument could contain hundreds of individual strings, but that is still just one argument with a cardinality of many. At the moment, because our function takes one argument ($input) it has an arity of one and can be written like this `hoax:round-geo#1`. This is its unique name, no other function can be called `hoax:round-geo` with an arity of one, and we should see an error if we try to do that. But we can define a function with the same name and a different arity, even if it has the same name.

This is useful because it allows us to define a default for one or more arguments, while still allowing other arguments to be provided. For our example, we know we want to round to five decimal places most of the time, but we want to leave it open for whoever is developing in the future whether to use that default. In that case, we would keep our function with an arity of one that takes only a geo string as input and automatically formats to five decimal places, but also write a function with an arity of two that takes as arguments that same geo string, and a number of decimal places to format it. Here's what that definition and documentation look like in our code for this stage: 

```xquery
(:~ 
 : hoax:round-geo() formats and rounds geographic coordinates.
 :
 : Arity-1 version supplies default precision of 5 and calls arity-2 version
 : Arity-2 version requires user-supplied precision as second argument
 :
 : Default precision of 5 is street-level accurate while also being brief enough to display
 :
 : @param $input : xs:string any lat or long value
 : @param $precision: xs:string any positive integer
 : @return xs:string
 :)
declare function hoax:round-geo($input as xs:string) as xs:string {
    hoax:round-geo($input, 5)
};

declare function hoax:round-geo($input as xs:string, $precision as xs:integer) as xs:string {
    format-number(
        number($input), 
        '0.' || string-join((1 to $precision) ! '0')
    )
};

``` 

Now instead of using `format-number` in our arity-1 function, we provide the second argument to the arity-2 function by default. The arity-2 function takes two arguments now, a string called `$input` and an integer called `$precision`. It evaluates the exact same set of nested XPath functions, except this time with some extra nesting, which use the number provided by `precision` to define our pattern, rather than using a default.

This is clever because it allows anyone writing code for the edition to use the function, either accepting the default by providing only the geo string as input, or in a more customized way by providing a second argument.

The code for this section is available at [10-user-defined-functions](https://github.com/Pittsburgh-NEH-Institute/hoaXed/blob/10-user-defined-functions/modules/functions.xqm) in the _functions.xqm_ file. Recall that we established this `functions.xqm` module separately from the rest of our modules. While this one does not evaluate on its own to a model we use in the application, we will invoke the functions we write here in other places, like those modules or _collection.xconf_. You can troubleshoot your functions by creating a mock input and output in a separate XQuery file in a temporary directory, like a test that helps you during development. It is always best practice to write your functions to tests that you devise and run regularly, so that a change you make when editing your functions that breaks its use in your application can be detected. Our next stage, 11-testing-functions, explains how to write and run tests that can protect your code from these breaking changes.

## Review

In this section, we cover user-defined functions in more depth. We introduce the idea that a function has arity, or a number of arguments it accepts, and we use arity to create a more extensible and robust `hoax:round-geo` function.