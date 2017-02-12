_**(Work in progress)**_

## IDE Friendly
Things to make wtPLSQL more IDE friendly?  (Interactive Development Environments like SQL*Developer and TOAD)

## Core Features
Following are the only wtPLSQL features available in the core.  All other features are options and require an optional installation.

* Split functionality into core and options.
* Include code coverage in core.
* Testing of private procedures/functions within a package.
* Able to run ad-hoc assertions (outside of Test Suite).
* Simpler installation scripts.
* Defined upgrade path from utPLSQL V1 or V2.
* PL/SQL driven testing.
* Unit testing non-package objects like table triggers and type bodies

## Features Removed
The following wtPLSQL features have been removed from the utPSQL V2 features.

* **utPLSQL V2 Functionality and APIs** - In utPLSQL V2, an extensive set of additional functionality and APIs were added to the existing V1 functionality and APIs.  These were installed as part of the core.  In wtPLSQL, these V2 functionality and APIs will be part of an option.
* **Required “prefixes” on names** - In utPLSQL V2, prefixes were required to run unit tests.  In wtPLSQL, prefixes will be optional.  If enabled, prefixes can be used to limit which test cases are executed.
* **Required setup and teardown procedures** - In utPLSQL V2, setup and teardown procedures were required in each test suite.  V2 also has a "per method setup" parameter to control startup and teardown timing/sequencing.  In wtPSQL, setup and teardown will be optional.  Setup and teardown can be written into a test suite package, or called automatically if prefixes are defined.  The "per method setup" parameter remains available to control startup and teardown timing.
* **Pre­setup of TestSuite/TestCase configuration** - In utPLSQL V2, there is an option to configure test suites and test cases for automated execution.  In wtPLSQL, this configuration will been moved into an option.
* **Compatibility with older Oracle database versions** - In utPLSQL V2, an extensive amount of source code is dedicated to the detection and adaptation of previous releases of Oracle, as far back as Oracle database version 6.  In wtPLSQL, the minimum edition of the oldest available Oracle database version will be required. Currently, Oracle XE 11gR2 is the minimum edition of the oldest available Oracle database version. Any testing of features in Oracle database releases beyond Oracle 11g XE will be included in Oracle edition and database version specific "options".
* **Single step installation** - In utPLSQL, a very sophisticated set of installation scripts was available.  The source code for these scripts is very complex.  wtPLSQL will use simpler installation scripts.  Each option will have it's own installation.  This will require multiple installation steps on the part of the DBA. (Simplicity of coding has priority over convenience of installation)
