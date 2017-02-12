_**(Work in progress)**_

### Contents
1. [Features](#features)
  1. [Code Coverage](#code-coverage)

# Features
The following features are available in the wtPLSQL core.  All other features are options and require additional installation.

## PL/SQL Driven Testing

## Stand Alone Assertions
(outside of Test Suite)

## Code Coverage

## Private Procedure Testing
Testing of private procedures/functions within a package.

## Non-Package Object Testing
Testing of non-package objects like table triggers and type bodies.

## Optional Setup/Teardown
In utPLSQL V2, setup and teardown procedures were required in each test suite.  V2 also has a "per method setup" parameter to control startup and teardown timing/sequencing.  In wtPSQL, setup and teardown are optional.  Setup and teardown can be written into a test suite package, or called automatically if prefixes are defined.  The "per method setup" parameter remains available to control startup and teardown timing.

## Optional prefixes
In utPLSQL V2, prefixes were required to run unit tests.  In wtPLSQL, prefixes will be optional.  If enabled, prefixes can be used to limit which test cases are executed.

## Simpler Installation Scripts
In utPLSQL V2, a very sophisticated set of installation scripts are available.  The source code for these scripts is very complex.  wtPLSQL will use simpler installation scripts for core and option installation.  This will require multiple installation steps on the part of the DBA. (Simplicity of coding has priority over convenience of installation)

## IDE Friendly
Things to make wtPLSQL more IDE friendly?  (Interactive Development Environments like SQL*Developer and TOAD)

# Minimum Installation
In utPLSQL V2, an extensive amount of source code is dedicated to the detection and adaptation of previous releases of Oracle, as far back as Oracle database version 6.  In wtPLSQL, the minimum edition of the oldest available Oracle database version will be required. Currently, Oracle XE 11gR2 is the minimum edition of the oldest available Oracle database version. Any testing of features in Oracle database releases beyond Oracle 11g XE will be included in Oracle edition and database version specific "options".

* **utPLSQL V2 Functionality and APIs** - In utPLSQL V2, an extensive set of additional functionality and APIs were added to the existing V1 functionality and APIs.  These were installed as part of the core.  In wtPLSQL, these V2 functionality and APIs will be part of an option.
* **Pre­setup of TestSuite/TestCase configuration** - In utPLSQL V2, there is an option to configure test suites and test cases for automated execution.  In wtPLSQL, this configuration will been moved into an option.
