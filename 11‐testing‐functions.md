## Goals

As we wrote at the end of the [previous section](10‐user‐defined‐functions), about user-defined functions, it’s common, when developing functions, to write tests that exercise those functions with different types of input and compare the actual result to the expected result. In this lesson you will learn about testing strategies, create tests for your `hoax:round-geo()` function, and verify that your function performs as expected.

## Unit testing 

The type of testing you’ll practice here is called *unit testing*, where a *unit* is a small, testable bit of functionality, such as a single user-defined function that accepts a bit of input and produces a bit of output. The point of unit testing is to test functions against any type of input they are likely to receive, so that your code will do what you want it to do in production with any realistic data. The rationale behind unit testing includes the following:

1. **Why test?** If your XQuery works correctly with your sample data it might not produce correct results with other realistic data. If you test your XQuery against different types of data, including data that might happen not to be in your immediate corpus, you’ll be able to check whether it is able to handle that alternative input correctly.
1. **Why test _units_?** If you test your application only at a larger scale (e.g., [*integration testing*](https://en.wikipedia.org/wiki/Integration_testing)) and something doesn’t work as it should, it may be difficult to identify the location of the coding mistake. Because a single unit test tests something small and isolated, if the test does not return the expected result the location of the mistake is easier to find.

Be aware that while testing can expose bugs in your code, testing cannot prove the absence of bugs. You code might have bugs that will show up with types of input that you failed to test, and your tests themselves might have bugs. Testing requires effort because you need to design, implement, and run the tests, and because it often isn’t realistic to think that you’ll test absolutely everything that you could possibly encounter, you’ll want to aim to balance the cost of testing and the likely benefit. 

eXistentializer creates space in the directory hierarchy for testing automatically: it creates a *tests* subdirectory with two files, *test-runner.xq* and *test-suite.xq*. These files work with [XQSuite](https://exist-db.org/exist/apps/doc/xqsuite), a test framework for XQuery that is supported by eXist-db. Below you’ll write your own tests in *test-suite.xq* and run them by evaluating *test-runner.xq*. You won’t edit *test-runner.xq*; all of your original code will go in *test-suite.xq* and *test-runner.xq* will just execute whatever it finds in *test-suite.xq*.

# RESUME HERE (djb)

Write tests for hoax:round-geo() in test-suite.xqm located in test/xqs

remove tests provided by eXistentializer

## Testing strategies

### Test-driven development

Blah blah blah

### When to add tests

Blah blah blah

### Regression testing

Testing is common in large projects with a lot of functionality. For such projects it’s common to run all tests after major changes to verify that code that used to work has not stopped working because of changes elsewhere (this is called *regression testing*). **DJB: ADD CI**

Why write tests? Test-driven development
Testing framework limited to comparing atomic values. It’s important to use uploaded data.'

Running tests locally vs using a workflow for Continuous Integration.

CI out of scope, might be useful for projects with a heavy/complex reliance on functions.
CI functionality is included out-of-the-box with the eXist-db generator for Yeoman: https://github.com/eXist-db/generator-exist


User perspective: fork
Checkout, build, install
View new code in resources and views/template
