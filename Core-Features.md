### Contents

1. [PL/SQL Driven Testing](#plsql-driven-testing)
1. Test anything in the Oracle database
1. Private Procedure/Function Testing within a Package
1. Built-in Code Coverage
1. Test Result Capture and Reporting
1. Stand Alone Assertion Execution
1. Schema-wide Testing
1. [Minimal Database Footprint](#minimal-database-footprint)
1. [Operation Overview](#operation-overview)

## PLSQL Driven Testing

User written Test Runner packages are a collections of assertions.  The simplest way to get started with testing is to start create a single assertion in a Test Runner package.  More assertions and supporting PL/SQL can be added to the Test Runner package until white-box testing is complete.  A Test Runner Package can also call other packages.  The Test Runner Package can also be the same as the package being tested (embedded Test Runner).

## Test anything in the Oracle database

* PL/SQL Packages, Procedures, Functions
* Table Constraints and Triggers
* Types and Type Bodies

## Test Result Capture and Reporting

* Database Query
* DBMS_OUTPUT

## Stand Alone Assertion Execution

A single assertion can be executed outside of the WTPLSQL.test_run procedure.  The results of the assertion will be output to DBMS_OUTPUT.  This also applies to a Test Runner WTPLSQL_RUN procedure that is executed outside of the WTPLSQL.test_run procedure.

## Code Coverage

The Datbase Object Under Test, or DBOUT, is a database object that is the target of a set of tests.  An annotation is used to identify the DBOUT in a Test Runner Package.  If the DBOUT annotation is missing from a Test Runner Package, no code coverage data is collected.  If more than one annotation occurs in a Test Runner Package, the first occurance is used.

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

## Minimal Database Footprint

In utPLSQL V2, an extensive amount of source code is dedicated to the detection and adaptation of previous releases of Oracle, as far back as Oracle database version 6.  In wtPLSQL, the minimum edition of the oldest available Oracle database version will be required. Currently, Oracle XE 11gR2 is the minimum edition of the oldest available Oracle database version. Any testing of features in Oracle database releases beyond Oracle 11g XE will be included in Oracle edition and database version specific "options".

## Operation Overview

When the WTPLSQL.test_run procedure is called, a Test Runner package name is passed in as a parameter.  The "WTPLSQL_RUN" procedure in the Test Runner is called after the DBOUT and IGNORED_LINES are determined.  An exception handler is used in the WTPLSQL package to catch any exceptions raised from a Test Runner Package.  Results from assertions are immediately stored in a Nested Table in the WTPLSQL package.  After the Test Runner completes execution, the results are transfered into temporary tables.  Additionaly, the WTPLSQL.test_all procedure will locate all Test Runner packages (containing the WTPLSQL_RUN procedure) and execute them with the WTPLSQL.test_run procedure.
