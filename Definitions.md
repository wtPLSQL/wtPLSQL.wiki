Contents

1. [Definitions for Java](#java)
1. [Definitions for JUnit](#junit)

## Java
These Java definitions are provided for reference

###Object
In computer science, an object can be a variable, a data structure, or a function, and as such, is a location in memory having a value and possibly referenced by an identifier.([Object (Computer Science) at Wikipedia](https://en.wikipedia.org/wiki/Object_(computer_science)))
###Class
In object-oriented programming, a class is an extensible program-code-template for creating objects, providing initial values for state (member variables) and implementations of behavior (member functions or methods) ([Class (Computer Programming) at Wikipedia](https://en.wikipedia.org/wiki/Class_(computer_programming)))

## JUnit
These definitions were taken from the [JUnit Team at GitHub](https://github.com/junit-team/junit/wiki)

### Assertion
JUnit provides overloaded assertion methods for all primitive types and Objects and arrays (of primitives or Objects).
### Test Runners
JUnit provides tools to define the suite to be run and to display its results. To run tests and see the results on the console, run this from a Java program.
### Suite
Using Suite as a test runner allows you to manually build a suite containing tests from many classes.
### Execution Order
From version 4.11, JUnit will by default use a deterministic, but not predictable, order(MethodSorters.DEFAULT). To change the test execution order simply annotate your test class using @FixMethodOrder and specify one of the available MethodSorters
### Test Fixture
A test fixture is a fixed state of a set of objects used as a baseline for running tests. The purpose of a test fixture is to ensure that there is a well known and fixed environment in which tests are run so that results are repeatable.
