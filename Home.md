# History

[Steven Feuerstein Designed and Developed utPLSQL (V1)](http://archive.oreilly.com/pub/a/oreilly/oracle/utplsql/)

[Steven Feuerstein's Recommendations for Unit Testing PL/SQL Programs](http://stevenfeuersteinonplsql.blogspot.com/2015/03/recommendations-for-unit-testing-plsql.html)

[utPLSQL V2 Documentation](https://utplsql.github.io/docs/index.html)

[utPLSQL V3 on GitHub](https://github.com/utPLSQL/utPLSQL)

# Background (Lots of Opinion Here)

Because of his reputation with Oracle's PL/SQL, Steven Feuerstein's utPLSQL has been widely adopted.  However, maintenance of the utPLSQL source code has become a problem with the latest utPLSQL V2 releases.  Inspection of the utPLSQL V2 source code reveals some very complex code pathways.  Much of this results from the layering of the V1 API on top of the V2 implementation.  There is no documentation on how the V1 layering was intended to work.  There is no documentation on the overall design of the V2 implementation.  There is no documentation on how to use the V2 API.  (Kudos to Paul Walker for an amazing job of maintaining the V2 code set.)  As a result, most all unit tests written with utPLSQL V2 use the V1 APIs.

The utPLSQL V3 project has taken a "clean sheet" approach.  While the complexity of the underlying utPLSQL V2 code set is no longer a problem, V3 is incompatable with V1 and V2.  The V3 project intends to resolve this problem at some point.  Before the "clean sheet" approach was adopted, the V3 team reviewed what has become the [utPLSQL_Lite project](https://github.com/DDieterich/utplsql_lite).  During the development of utPSQL_lite, several aspects of PL/SQL unit testing became obvious:
* Code coverage must be deeply integrated into the design.
* Unit test result storage is critical for large test suites.

# Random Thoughts

* PL/SQL IDE friendly
  * GUI based editor
  * Automated formatting of query results
  * DBMS_OUTPUT
* Optional Continuous Integration - Hudson/Jenkins
* Optional APEX Integration
* [Whitebox](https://en.wikipedia.org/wiki/White-box_testing) vs. [XUnit](https://martinfowler.com/bliki/Xunit.html) vs. [TDD](http://agiledata.org/essays/tdd.html)

# New Features

* Split functionality into core and add-ons.
* Include code coverage in core.
* Testing of private procedures/functions within a package.
* Able to run ad-hoc assertions (outside of Test Suite).
* Simplified installation/repository
* Defined upgrade path from utPLSQL V2
* PL/SQL driven testing.
* Unit testing non-package objects like table triggers and type bodies

# Features Removed from Core that were included in utPLSQL V2

* **utPLSQL V2 API and Functionality** - Move V2 API and functionality into an add-on.
* **Required “prefixes” on names** - Prefixes will be optional.  If enabled, prefixes can be used to limit test cases.
* **Required setup and teardown procedures** - Setup and teardown procedures will be optional.  They can be written into the test package or called automatically if prefixes are defined.  The "per method setup" parameter is also available to control startup and teardown timing.
* **Pre­setup of TestSuite/TestCase configuration** - Pre­setup of TestSuite/TestCase configuration would/could be an option in an add-on.  The core would not have provisions for any kind of presetup.  All core configuration is done in the PL/SQL package that drives each TestSuite, or as a wtplsql.run procedure parameter.
* **Compatibility with older Oracle database versions** - Current releases of wtPLSQL should support the oldest available database version from Oracle. That would limit current compatibility to Oracle XE 11gR2. 
  * Any testing of features beyond those capabilities would/could be available in "add-ons".
  * Current releases of wtPLSQL should support all editions.. enterprise, standard and XE.
* **Single step installation** - Replace the very complex installation script with simpler scripts.  Each add-on has it's own installation requiring multiple installation steps. (Simplicity of coding has priority over convenience of installation)
