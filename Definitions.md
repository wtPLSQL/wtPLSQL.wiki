### Contents
1. [Definitions for Java](#java)
1. [Definitions for JUnit](#junit)
1. [Definitions for JUnit XML For Jenkins](#junit-xml-for-jenkins)
1. [Definitions for Oracle Database](#oracle-database)
1. [Definitions for wtPLSQL](#wtPLSQL)

***
# Java
These Java definitions are provided for reference
###Object
In computer science, an object can be a variable, a data structure, or a function, and as such, is a location in memory having a value and possibly referenced by an identifier.([Object (Computer Science) at Wikipedia](https://en.wikipedia.org/wiki/Object_(computer_science)))
###Class
In object-oriented programming, a class is an extensible program-code-template for creating objects, providing initial values for state (member variables) and implementations of behavior (member functions or methods) ([Class (Computer Programming) at Wikipedia](https://en.wikipedia.org/wiki/Class_(computer_programming)))

***
# JUnit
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

***
# JUnit XML For Jenkins
These definitions are based around the JUnit XML for Jenkins requirement.  There is some translating required as the Oracle database is relational, not object oriented.  Additionally, the Jenkins XML specification has some nuances that are not obvious.
[How Jenkins CI Parses and Displays JUnit Output](http://nelsonwells.net/2012/09/how-jenkins-ci-parses-and-displays-junit-output/)
[Jenkins vs JUnit XML Format](https://pzolee.blogs.balabit.com/2012/11/jenkins-vs-junit-xml-format/)
### Class
Java Unit Under Tested (UUT).  In the Oracle database, this equates to a database object
### Package
Collection of Classes.  In the Oracle database, this equates to a database schema.
### Assertion
Simple PASS/FAIL test.
### TestCase
Collection of Assertions with a common Class.
### TestSuite
Collection of TestCases.

***
# Oracle Database
Note: Some Oracle database terms overlap with Object Oriented terms.
### Database Object
Listed in USER_OBJECTS.  Examples include packages, types, and tables.
### Schema
Database owner of a database object.

***
# wtPLSQL
These a the working definitions for the wtPLSQL project.
### DOUT
Database Object Under Test.  Name of the database object being tested.
### Assertion
Simple PASS/FAIL test.
### TestCase
Collection of Assertions within a PL/SQL package procedure.  Other software included in each TestCase include setup, teardown, and intermediate setups (Test Fixtures).  Assertions are part of the procedure execution.  Each TestCase is custom written.
### TestSuite
Collection of TestCases with a common DOUT within a PL/SQL package.  TestCases are executed in alphanumeric order.  Each TestSuite is custom written.
### Test runner
The UTPLSQL.run procedure installed as part of the utPLSQL software.
### Test Package
Synonymous with Test Suite. This is the PL/SQL package that is run by the Test Runner "UTPLSQL.run".  The name of the Test Suite is taken from the name of this package.
