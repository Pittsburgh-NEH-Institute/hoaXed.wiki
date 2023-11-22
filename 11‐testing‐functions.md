## Goals

As we wrote at the end of the [previous section](10‐user‐defined‐functions), about user-defined functions, it’s common, when developing functions, to write tests that exercise those functions with different types of input and compare the actual result to the expected result. In this lesson you will learn about testing strategies, create tests for your `hoax:round-geo()` function, and verify whether your function performs as expected.

## Unit testing 

The type of testing you’ll practice here is called *unit testing*, where a *unit* is a small, testable bit of functionality, such as a single user-defined function that accepts a bit of input and produces a bit of output. One challenge of unit testing is to anticipate all of the types of input your function is likely to receive and verify that the output is what you expect, so that you can be reasonably confident that your code will do what you want it to do in production with any realistic data. The rationale behind unit testing includes the following:

1. **Why test?** Even if your XQuery works correctly with your sample data, it nonetheless might not produce correct results with other realistic data. If you test your XQuery against different but realistic types of data, though, including data that might happen not to be in your immediate corpus, you’ll be able to check whether it is able to handle that alternative input correctly.
1. **Why test _units_?** If you test your application only at a larger scale (e.g., [*integration testing*](https://en.wikipedia.org/wiki/Integration_testing)) and something doesn’t work as it should, it may be difficult to identify the location of the coding mistake. Because a unit test exercises a small and isolated part of your code, if the test does not return the expected result, the location of the mistake is easier to find.

Be aware that while testing can expose bugs in your code, testing cannot prove the absence of bugs (see below). Your code might have bugs that will show up with types of input that you didn’t think to test, and your tests themselves might have bugs. Testing requires effort because you need to design, implement, and run the tests, and because it often isn’t realistic to think that you’ll test absolutely everything that you could possibly encounter, you’ll want to aim to balance the cost of testing against the likely benefit. 

eXistentializer automatically creates a location in the project’s directory hierarchy for testing: it creates a *tests* subdirectory with two files, *test-runner.xq* and *test-suite.xq*. These files work with [XQSuite](https://exist-db.org/exist/apps/doc/xqsuite), a test framework for XQuery that is supported by eXist-db. Below you’ll write your own tests in *test-suite.xq* and run them by evaluating *test-runner.xq*. You won’t edit *test-runner.xq*; all of your original code will go in *test-suite.xq* and *test-runner.xq* will just execute whatever it finds in *test-suite.xq*.

## Exploring some sample tests

### Sample function

When you create a new project repo with *eXistentializer* it creates a sample function and some sample tests for that function. The function, in *modules/lib.xql*, looks like:

```xquery
xquery version "3.0";

module namespace f="http://www.obdurodon.org";

declare function f:factorial($n as xs:int) as xs:int {
    if ($n = 1) then
        1
    else
       $n * f:factorial($n - 1)
};
```

User-defined functions must be in a namespace, so eXistentializer specifies a namespace (`http://www.obdurodon.org`) and binds it to a namespace prefix (`f:`); you’ll probably want to change those for your own functions to use values that are meaningful for your project (XQuery won’t care, but meaningful names make your code easier to understand). This particular function takes an integer `$n` as input and uses it to compute the nth factorial value, so if you were testing this function you might want to test the different types of input it might reasonably receive and ensure that the output is correct.

### Sample tests

Your datatyping will already raise an error on any input that is not a single integer value, and your code uses an `if/else` construction to deal with two possible types of input values: the value `1` and any other value that makes it past the datatypeing check, that is, any other integer value. The tests that eXistentializer creates for this function look like:

```xquery
xquery version "3.0";

module namespace tests="http://www.obdurodon.org/tests";
import module namespace f="http://www.obdurodon.org" at "../modules/lib.xql";
declare namespace test="http://exist-db.org/xquery/xqsuite";

declare
    %test:arg("n", 1) %test:assertEquals(1)
    %test:arg("n", 5) %test:assertEquals(120)
    %test:arg("n", 1) %test:assertEquals(10000) (: should fail :)
function tests:factorial($n as xs:int) as xs:int {
    f:factorial($n)
};
```

After declaring namespaces and importing your library module, which contains the `f:factorial()` function, you declare three tests. For each of them you supply a value for `$n` and assert the value that the function will return. One of the tests is designed to fail so that you can see what the output of a failed test looks like, but in practice you will probably want your tests to succeed. You can test for relationships other than equality; see the link to the XQSuite documentation, above, for details.

You can run the test suite by evaluating *test-runner.xq* (not *test-suite.xq*) in VSCode or in eXide. The VSCode output looks like:

```xml
<testsuites>
    <testsuite package="http://www.obdurodon.org/tests" timestamp="2023-11-15T17:32:47.901-05:00" tests="3" failures="1" errors="0" pending="0" time="PT0.002S">
        <testcase name="factorial" class="tests:factorial"/>
        <testcase name="factorial" class="tests:factorial"/>
        <testcase name="factorial" class="tests:factorial">
            <failure message="assertEquals failed." type="failure-error-code-1">10000</failure>
            <output>1</output>
        </testcase>
    </testsuite>
</testsuites>
```

The attributes on the `<testsuite>` element tell you that the system ran three tests with one failure, as you expected, and it supplies additional information about the failure.

Is this testing adequate? Your datatyping requires a single integer as input, but what if the integer is zero or a negative value? If you add the following test:

```xquery
%test:arg("n", 0) %test:assertEquals(1)
```

the system reports an error (not a failure) in both the attributes on the `<testsuite>` element and `<testcase>` element below:

```xml
<testcase name="factorial" class="tests:factorial">
    <error type="java:java.lang.StackOverflowError" message=""/>
</testcase>
```

Testing with a negative value also raises an error, and if you cared about computing factorial values, you would want to modify the function to guard against these errors. *0!* (the exclamation mark is the factorial operator) is defined mathematically as equal to *1*, so if you care about accepting it as input, you could add it to your initial `if` clause. You can exclude negative input values by changing the input type to `xs:nonNegativeInteger` (or negative input values and also zero with `xs:positiveInteger`) and casting (converting) the value to the correct datatype before passing it to the function, but the general takeaway is that both authoring and testing functions means thinking about the type of data they might receive and how you want them to respond.

## Writing tests for `hoax:round-geo()`

### The `hoax:round-geo()` functions

In this project your function library is called *modules/functions.xqm* and it looks as follows:

```xquery
xquery version "3.1";

(:==========
Import module (hoax), tei (tei), and model (m) namespaces
==========:)
module namespace hoax="http://www.obdurodon.org/hoaxed";
declare namespace m = "http://www.obdurodon.org/model";
declare namespace tei = "http://www.tei-c.org/ns/1.0";
declare namespace html="http://www.w3.org/1999/xhtml";

(: Geo functions:)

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

There are two functions in this library that share the name `hoax:round-geo()`, one with arity-1 and the other with arity-2, and you’ll want to write tests for both of them. The arity-2 function lets the user supply both the number to be rounded and the precision (number of digits to the right of the decimal point); the arity-1 function accepts only the number to be rounded and then supplies the value `5` as the preceision when it passes the actual work along to the arity-2 function. Pause for a moment and think about how you might want to test these functions …

### Test for `hoax:round-geo()`

A possible set of tests for `hoax:round-geo()` is:

```xquery
xquery version "3.0";

(: https://github.com/joewiz/exist/wiki/xqsuite :)

module namespace tests="http://hoax.obdurodon.org/tests";
declare namespace test="http://exist-db.org/xquery/xqsuite";

import module namespace hoax="http://www.obdurodon.org/hoaxed" at "../modules/functions.xqm";

declare namespace m = "http://www.obdurodon.org/model";
declare namespace tei="http://www.tei-c.org/ns/1.0";

(: geo functions :)
declare
    %test:arg('input', '51.513974')
    %test:assertEquals('51.51397')
    %test:arg('input', '51.3')
    %test:assertEquals('51.30000')
    %test:arg('input', '-.3')
    %test:assertEquals('-0.30000')
    function tests:test-round-geo($input as xs:string) as xs:string {
        hoax:round-geo($input)
    };

declare
    %test:arg('input', '51.513979')
    %test:arg('precision', 4)
    %test:assertEquals('51.5140')
    %test:arg('input', '51.3')
    %test:arg('precision', 4)
    %test:assertEquals('51.3000')
    %test:arg('input', '-.3')
    %test:arg('precision', 3)
    %test:assertEquals('-0.300')
    function tests:test-round-geo($input as xs:string, $precision as xs:integer) as xs:string {
        hoax:round-geo($input, $precision)
    };
```

The first group of tests calls the arity-1 function and the second group calls the arity-2 function. Because the main purpose of the function is to create rounded output in conformity with the specified (or default) precision, the tests supply different precision values and expect different results. There are six tests in the suite, and when we run them the system reports that all succeed. The arity-1 version rounds to five places, so we test with input that has fewer than 5 places, exactly 5 places, and more than 5 places, that is, with a representative sample of possibilities. For the arity-2 version we vary both the number of decimal places in the input and the specified precision.

## Testing strategies

### Test-driven development

*Test-driven development* is a development methods that begins by writing tests for a skeletal function even before you create the actual  functionality you need. The tests will fail initially because you haven’t written a meaningful function body yet, and you then edit the function body until your tests succeed. In practice you may find yourself working on both functions and tests in tandem, but one advantage of writing tests before anything else is that it helps you avoid writing functions that cannot easily be tested.

### Expected results

It’s common when developing tests to start by specifying real input but arbitrary (that is, incorrect) output, let the test fail and report the returned value, and then copy and paste the returned value into the test as the expected value. The advantage of this approach is that you let the function perform the computation for you, but that’s useful only if you verify that the result is, indeed, correct, and don’t trust it without verification. That is, you might want to use this approach to save time, but if you automatically trust the result without verifying that it is correct, you aren’t really testing your function.

### Adding tests

It’s common to write tests like the ones above for any significant user-defined function as you develop the function, whether first (test-driven development; see above) or after you think the function is complete and operating correctly. It’s likely, though, that some of your functions will turn out to have incomplete or incorrect behavior that you hadn’t anticipated, and whenever you change a function to resolve a bug, it’s good practice to add a test that confirms that the function is now dealing with the input correctly. Some projects operate with a requirement that any bug fix that is incorporated into the code base must be accompanied by a test that would have failed before the change to the code and that now passes.

### Regression testing

Large projects with a lot of functionality may accumulate hundreds of tests or more, and it’s common to run all tests after major changes to verify that code that used to work has not stopped working because of changes elsewhere. This is called *regression testing*, that is, testing for situations where code that used to operate correctly has ceased to do so. At a minimum, it’s good practice to run all tests before issuing a release.

### Continuous integration(CI)

Continuous integration (CI) is a development strategy that runs tests automatically in response to certain events, such as pushes to GitHub. On a large project with multiple developers, CI can ensure that everything is tested in response to every change, while for smaller projects you may find it more convenient to run your test suite manually whenever you consider it appropriate and useful. eXistentializer does not set up CI functionality, but it is included out of the box with the [eXist-db generator for Yeoman](https://github.com/eXist-db/generator-exist), which is a more feature-rich alternative to eXistentializer.

## Taking stock

In this lesson we explored how , when, and why we develop tests for user-defined functions. We looked at sample tests for a sample factorial function, and then the sort of tests we would use in Real Life to ensure that geo-coordinates were being formatted and rendered the way we expected. Finally, we closed by surveying aspects of testing strategies, ranging from test-driven development to continuous integration.

____

## Notes

The statement about how testing can prove the presence, but not the absence, of bugs is from Edsger W. Dijkstra’s unpublished [On the reliability of programs](https://www.cs.utexas.edu/users/EWD/transcriptions/EWD03xx/EWD303.html).
