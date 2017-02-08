### Contents
1. [History](#history)
1. [Definitions](#definitions)
1. [Background](#background)
1. [Goals](#goals)
  1. [Simple Framework](#simple-framework)
  1. [Robust Framework](#robust-framework)
  1. [Dynamic Testing](#dynamic-testing)
  1. [White Box Testing](#white-box-testing)
  1. [Oracle Database Objects](#oracle-database-objects)
1. [Unit Testing](#unit-testing)
  1. [Isolation](#isolation)
  1. [Transience](#transience)
1. [Test Driven Development](#test-driven-development)
1. [Random Thoughts](#random-thoughts)
1. [Features Added](#features-added)
1. [Features Removed](#features-removed)

## History
Following are some links regarding the history of utPLSQL.

* [Steven Feuerstein Designed and Developed utPLSQL (V1)](http://archive.oreilly.com/pub/a/oreilly/oracle/utplsql/)
* [Steven Feuerstein's Recommendations for Unit Testing PL/SQL Programs](http://stevenfeuersteinonplsql.blogspot.com/2015/03/recommendations-for-unit-testing-plsql.html)
* [utPLSQL V2 Documentation](https://utplsql.github.io/docs/index.html)
* [utPLSQL V3 on GitHub](https://github.com/utPLSQL/utPLSQL)

## Definitions
See these pages for helpful definitions.

* [[Definitions for XUnit|Definitions-for-XUnit]]
* [[Definitions for JUnit|Definitions-for-JUnit]]
* [[Definitions for Oracle Database|Definitions-for-Oracle-Database]]
* [[Definitions for wtPLSQL|Definitions-for-wtPLSQL]]
* [[Definitions for JUnit for Jenkins|Definitions-for-JUnit-XML-for-Jenkins]]

## Background
Because of his reputation with Oracle's PL/SQL, Steven Feuerstein's utPLSQL has been widely adopted.  However, maintenance of the utPLSQL source code has become a problem with the latest utPLSQL V2 releases.  Inspection of the utPLSQL V2 source code reveals some very complex code pathways.  Much of this results from the layering of the V1 API on top of the V2 implementation.  There is no documentation on how the V1 layering was intended to work.  There is no documentation on the overall design of the V2 implementation.  There is no documentation on how to use the V2 API.  (Kudos to @PaulWalkerUK for an amazing job of maintaining the V2 code set.)  As a result, most all unit tests written with utPLSQL V2 use the V1 APIs.

The utPLSQL V3 project has taken a "clean sheet" approach.  While the complexity of the underlying utPLSQL V2 code set is no longer a problem, V3 is incompatable with V1 and V2.  (The V3 project intends to resolve this problem at some point.)  Additionally, the utPLSQL V3 project has taken a distinctly object oriented direction.  This is apropos, given that Steven Feuerstein subtitles utPLSQL as "JUnit for PLSQL".  The V3 project has also adopted other aspects of JUnit testing like annotations.  It is a clever and useful approach and will be familiar to Java developers.

Before the "clean sheet" approach was adopted, the V3 team reviewed what is now the [utPLSQL_Lite project](https://github.com/DDieterich/utplsql_lite).  The utPSQL_Lite project was not a "clean sheet" approach and did not include any direction toward object oriented.  As described in the project, utPSQL_Lite was an effort to create a simplified utPLSQL core with the use of add-ons to achieve additional functionality.  This project, wtPLSQL, is a continuation (fork) of the utPLSQL_Lite project.

## Goals
This project focuses on providing a **simple**, yet **robust**, framework for **dynamic**, **white box** testing of **Oracle Database Objects**.

### Simple Framework
[Kent wants people to control their own environment, so he liked to have each team build the framework themselves](https://martinfowler.com/bliki/Xunit.html)

wtPLSQL is an attempt to allow PL/SQL developers to be PL/SQL developers.  The test suites are entirely user-written in PL/SQL.  The framework supplies resources for collecting and reporting information on those test suites.  Through its simplified architecture and open source approach, extensions of the functionality are relatively easy.

### Robust Framework
[Robustness is the ability of a computer system to cope with errors during execution](https://en.wikipedia.org/wiki/Robustness_(computer_science))

wtPLSQL includes provisions for the following errors during execution:
* Un-handled test suite exceptions
* Storage of a large test suite result sets
* Isolation of test suite results during concurrent test runs.

### Dynamic Testing
[Testing that takes place when the program itself is run.](https://en.wikipedia.org/wiki/Software_testing#Static_vs._dynamic_testing)

wtPLSQL supports testing of source code during its execution.  It is not a static code analyzer or a guide for review meetings.

### White Box Testing
[Tests internal structures or workings of a program](https://en.wikipedia.org/wiki/Software_testing#White-box_testing)

The [essence of white box testing](https://en.wikipedia.org/wiki/White-box_testing#Overview) is the careful testing of the application at the source code level to prevent any hidden errors later on.  A key measure of completeness for this kind of testing is the [code coverage](https://en.wikipedia.org/wiki/Code_coverage) of the test.  A complete white box test will achieve 100% code coverage.  This does not guarantee all aspects of the code have been tested, but it does ensure that all pathways have been tested.

An important part of establishing code coverage is identifying what code is being tested. In wtPLSQL, DBOUT (DataBase Object Under Test) is the term used to identify the code being tested. Upon identifying the DBOUT, wtPLSQL can gather and report information regarding code coverage.

### Oracle Database Objects
[Some of the (database) objects that schemas can contain are Packages, Procedures, Functions, Triggers, and Views.](https://docs.oracle.com/database/122/CNCPT/tables-and-table-clusters.htm#GUID-7567BE77-AFC0-446C-832A-FCC1337DEED8)

utPLSQL V1 and V2 were targeted for the testing of PL/SQL packages.  However, other database objects need to be tested as well.  PL/SQL procedures and functions that are created outside of packages need to be tested.  Triggers contain PL/SQL and need to be tested.  With the addition on inline functions in SQL, views can contain PL/SQL as well.  [Oracle Type Bodies](https://docs.oracle.com/database/122/ADOBJ/object-methods.htm#ADOBJ00202) also include PL/SQL procedures and functions.  All of these database objects can be tested with wtPSQL.

In wtPLSQL, the DBOUT can be any of the following PL/SQL objects:
* Packages
* Procedures (standalone)
* Functions (standalone)
* Triggers
* Views (Not yet implemented)

## Unit Testing
As mentioned above, white box testing can occur at various levels of development, including:
* unit testing
* integration testing
* regression testing.

This project focuses on white box testing instead of unit testing in order to avoid some controversial aspects of unit testing, namely isolation and transience.

### Isolation
A unit test should [usually not go outside of its own class boundary](https://en.wikipedia.org/wiki/Unit_testing#Description)

In OO (object oriented) programming, object data is transient.  This is due to the nature of object instantiation.  Persistence of object data beyond the instance of an object is banished to non-OO components.  Since the unit test movement gained its largest following in OO, the idea of testing persisted object data is an unfortunate distraction.  This has evolved into the idea that testing a database interface should always involve the use of a [fake or mock](https://en.wikipedia.org/wiki/Test-driven_development#Fakes.2C_mocks_and_integration_tests) to **isolate** the unit under test from the influence of these non-OO components.

Transactional data (ACID compliance) introduces a complexity to the persistence of object data. Attempting to fake this complexity is very difficult.  Particularly difficult is the determination of how much functionality to include in the fake, especially when the storage of the data is the main purpose for the system.  By removing the focus on unit level testing (i.e. removing the need for **isolation**), wtPLSQL allows a "unit test" on a DBOUT to integrate functionality from other system components.

### Transience
A unit test should set up a known good state before the tests and [return to the original state after the tests](https://en.wikipedia.org/wiki/XUnit#Test_fixtures)

There are many arguments to be made regarding the idea of a known good state in a database.  The only sure way to achieve a known good state is to leave the the database unchanged after a unit test.  Ideally, a process that would setup (insert) and tear down (delete) data in the database could leave the database unchanged.  However, many Oracle database implementations include additional functionality that make this more difficult.
* Complex data setup
* Additional processing called by the DBOUT that is unknown or poorly defined
* Built-in auditing

Unit testing of a DBOUT that is actually considered integration testing of other database objects (no mocks or fakes) is not bound by the transience aspect.  Artifacts from multiple test runs can remain in the database after the testing is complete.  Additionally, artifacts from previous tests can reveal unexpected problems with other data remaining in the database.  Revealing these unexpected problems is a positive side effect of not implementing transience for database storage.  (This is white box testing, not test driven development.)

## Test Driven Development
With TDD (Test Driven Development), [you write a test before you write just enough production code to fulfill that test](http://agiledata.org/essays/tdd.html)

White box testing is not test driven development.  100% code coverage is not a goal of TDD and is not desirable under the TDD approach to development.  Conversely, isolation and transience are welcomed mechanisms to assist in getting tests to pass quickly in TDD.

## Random Thoughts

* PL/SQL IDE friendly
  * GUI based editor
  * Automated formatting of query results
  * DBMS_OUTPUT
* Optional Continuous Integration - Hudson/Jenkins
* Optional APEX Integration

## Features Added

The following wtPLSQL features have been added to the utPSQL V2 features.

* Split functionality into core and add-ons.
* Include code coverage in core.
* Testing of private procedures/functions within a package.
* Able to run ad-hoc assertions (outside of Test Suite).
* Simplified installation/repository
* Defined upgrade path from utPLSQL V2
* PL/SQL driven testing.
* Unit testing non-package objects like table triggers and type bodies

## Features Removed
The following wtPLSQL features have been removed from the utPSQL V2 features.

* **utPLSQL V2 Functionality and APIs** - In utPLSQL V2, an extensive set of additional functionality and APIs were added to the existing V1 functionality and APIs.  These were installed as part of the core.  In wtPLSQL, these V2 functionality and APIs will be part of an add-on.
* **Required “prefixes” on names** - In utPLSQL V2, prefixes were required to run unit tests.  In wtPLSQL, prefixes will be optional.  If enabled, prefixes can be used to limit which test cases are executed.
* **Required setup and teardown procedures** - In utPLSQL V2, setup and teardown procedures were required in each test suite.  V2 also has a "per method setup" parameter to control startup and teardown timing/sequencing.  In wtPSQL, setup and teardown will be optional.  Setup and teardown can be written into a test suite package, or called automatically if prefixes are defined.  The "per method setup" parameter remains available to control startup and teardown timing.
* **Pre­setup of TestSuite/TestCase configuration** - In utPLSQL V2, there is an option to configure test suites and test cases for automated execution.  In wtPLSQL, this configuration will been moved into an add-on.
* **Compatibility with older Oracle database versions** - In utPLSQL V2, an extensive amount of source code is dedicated to the detection and adaptation of previous releases of Oracle, as far back as Oracle database version 6.  In wtPLSQL, the minimum edition of the oldest available Oracle database version will be required. Currently, Oracle XE 11gR2 is the minimum edition of the oldest available Oracle database version. Any testing of features in Oracle database releases beyond Oracle 11g XE will be included in Oracle edition and database version specific "add-ons".
* **Single step installation** - In utPLSQL, a very sophisticated set of installation scripts was available.  The source code for these scripts is very complex.  wtPLSQL will use simpler installation scripts.  Each add-on will have it's own installation.  This will require multiple installation steps on the part of the DBA. (Simplicity of coding has priority over convenience of installation)
