## Goals

As we wrote at the end of the [previous section](10‐user‐defined‐functions), about user-defined functions, it’s common, when developing functions, to write tests that exercise those functions with different types of input and compare the actual result to the expected result. In this lesson we you will tests for your `hoax:round-geo()` function and verify the it performs as expected.

## Unit testing 

The type of testing you’ll practice here is called *unit testing*, where a *unit* is a small, testable bit of functionality. The point of unit testing is to test functions against any type of input they are likely to receive. The rationale behind unit testing is that if you test your application only at a larger scale (e.g., [*integration testing*](https://en.wikipedia.org/wiki/Integration_testing)) and something breaks it may be difficult to identify the location of the coding mistake. Because a single unit test tests some small and isolated, if the test does not return the expected result the location of the mistake is easier to find.

eXistentializer creates space for testing automatically: it creates a *tests* subdirectory with two files, *test-runner.xq* and *test-suite.xq*. These files work with [XQSuite](https://exist-db.org/exist/apps/doc/xqsuite), a test framework for XQuery that is supported by eXist-db. Below you’ll write your own tests in *test-suite.xq* and run them by evaluating *test-runner.xq*. You won’t edit *test-runner.xq*; all of your original code will go in *test-suite.xq* and *test-runner.xq* will just execute whatever it finds in *test-suite.xq*.

# RESUME HERE (djb)

Write tests for hoax:round-geo() in test-suite.xqm located in test/xqs

remove tests provided by eXistentializer

Why write tests? Test-driven development
Testing framework limited to comparing atomic values. It’s important to use uploaded data.'

Running tests locally vs using a workflow for Continuous Integration.

CI out of scope, might be useful for projects with a heavy/complex reliance on functions.
CI functionality is included out-of-the-box with the eXist-db generator for Yeoman: https://github.com/eXist-db/generator-exist


User perspective: fork
Checkout, build, install
View new code in resources and views/template
