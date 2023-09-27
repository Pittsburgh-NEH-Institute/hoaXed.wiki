[in progress]
## Goals

This section expands on user-defined functions introduced in stage 9 (09 indexing fields). As we mention there, function libraries offer hundreds of functions, but for your research-oriented edition you may find that you require custom or specific functions which are not offered by a library. In most cases, you will find you develop a function while writing a module, to solve a unique problem you come across. Knowing how to declare and use that function in a separate module that is available to your entire application, not just in the specific feature you're developing then, will help you with consistency and 

XPath function definition: function is defined by its name and its arity (not just name!)

Introduce and explain user-defined functions with functions.xqm

Write, integrate, and refactor the hoax:round-geo() function for arity 1 and arity 2

Why are we allowed to call these functions the same thing?

Discuss choices about function design that affect your choices (APIs we want to use, user assumptions about precision, etc)

notes on file choices and conventions

What are the differences among .xq, .xql, .xquery, and .xqm?

Should we change our file naming conventions? (possibly yes)
REF: Pg 123 in XQuery for Humanists, use xq for main modules, xqm for library modules
REF: Eric and adam: roman num 13, use xq for main modules, xqm for library modules
REF: Priscilla: pg 206, gives example of library that uses .xqm, but no discussion of file names
REF: TEI Publisher: uses .xql for most things that aren’t explicitly function libraries

Why did we start using .xql? I originally used Punch code to model conventions, let's keep using .xql (this has gone on too long)