### Contents
1. [PL/SQL Driven Testing](#plsql-driven-testing)
1. [Test Anything in the Oracle Database](#test-anything-in-the-oracle-database)
1. [Built-in Code Coverage](#built-in-code-coverage)
1. [Built-in Schema-wide Testing](#built-in-schema-wide-testing)
1. [Test Result Capture and Reporting](#test-result-capture-and-reporting)
1. [Stand Alone Assertion Execution](#stand-alone-assertion-execution)
1. [Optional Setup and Teardown](#optional-setup-and-teardown)
1. [Simpler Installation Scripts](#simpler-installation-scripts)
1. [Private Procedure Testing within a Package](#private-procedure-testing-within-a-package)
1. [Minimal Database Footprint](#minimal-database-footprint)
1. [Operation Overview](#operation-overview)

## PLSQL Driven Testing
User written Test Runner packages are a collections of assertions.  The simplest way to get started with testing is to create a single assertion in a Test Runner package.  More assertions and supporting PL/SQL can be added to the Test Runner package until white-box testing is complete.  A Test Runner Package can also call other packages.  Groups of assertions can be separated into Test Cases.  The Test Runner package can also be the same package as the package being tested (embedded Test Runner).

## Test Anything in the Oracle database
* PL/SQL Packages, Procedures, Functions
* Table Constraints and Triggers
* Types and Type Bodies
Because the Test Runner packages are user written, they can be used to test anything in the database.

## Built-in Code Coverage
The Datbase Object Under Test, or DBOUT, is a database object that is the target of a set of tests.  An annotation is used to identify the DBOUT in a Test Runner Package.  If the DBOUT annotation is missing from a Test Runner Package, no code coverage data is collected.  If more than one annotation occurs in a Test Runner Package, the first occurance is used. 
 Additional annotations are used to exclude source code lines from the code coverage data.

    DBOUT RegExp:
       "--%WTPLSQL_set_dbout[(][[:alnum:]_$#]+[)]%--"
    DBOUT Example Annotation:
       --%WTPLSQL_set_dbout(SAMPLE_DB_OBJECT)%--
    Ignore RegExp:`
       "--%WTPLSQL_(begin|end)_ignore_lines%--"
    Ignore Example Annotation:
       --%WTPLSQL_begin_ignore_lines%--`

DBMS_PROFILER is unable to capture the execution of some types of PL/SQL source.  A table of source code text is maintained to remove these lines from the code coverage counts.

## Built-in Schema-wide Testing
wtPLSQL will locate and execute all Test Runner packages in a schema.  This is done by finding all packages with a WTPLSQL_RUN procedure that has no parameters.  There is no requirement to pre-define the Test Runners in a schema.

## Test Result Capture and Reporting
* Database Query
* DBMS_OUTPUT

## Stand Alone Assertion Execution
In utPLSQL V2, executing an assertion outside of the test execution procedure produced an error message.  wtPLSQL allows a single assertion can be executed outside of the WTPLSQL.test_run procedure.  The results of the assertion will be output to DBMS_OUTPUT.  The result is the same when executing a WTPLSQL_RUN procedure in a Test Runner package.

## Private Procedure Testing within a Package
One of the difficult parts of testing a package is testing the private "internals" within the package.  With wtPLSQL, the Test Runner procedure (WTPLSQL_RUN) can be included, or embedded, in the package that is being testing.  In this way, the Test Runner has full access to all internal procedures and variables.  It also keeps the package and the test together.  The Test Runner can be "hidden" in the production deployment by using the "PLSQL_CCFLAGS" conditional compilation select directives.  If the directive is missing, FALSE is assumed:
* "WTPLSQL_ENABLE:TRUE"

## Optional Setup and Teardown
In utPLSQL V2, setup and teardown procedures were required in each test suite.  V2 also has a "per method setup" parameter to control startup and teardown timing/sequencing.  In wtPSQL, setup and teardown are optional.  Setup and teardown are written into a Test Runner package.

## Simpler Installation Scripts
In utPLSQL V2, a very sophisticated set of installation scripts are available.  The source code for these scripts is very complex.  wtPLSQL will use simpler installation scripts for core and option installation.  This will require multiple installation steps on the part of the DBA. (Simplicity of coding has priority over convenience of installation)

## Minimal Database Footprint
In utPLSQL V2, an extensive amount of source code is dedicated to the detection and adaptation of previous releases of Oracle, as far back as Oracle database version 6.  In wtPLSQL, the minimum edition of the oldest available Oracle database version will be required. Currently, Oracle XE 11gR2 is the minimum edition of the oldest available Oracle database version. Any testing of features in Oracle database releases beyond Oracle 11g XE will be included in Oracle edition and database version specific "options".

## Operation Overview
When the WTPLSQL.test_run procedure is called, a Test Runner package name is passed in as a parameter.  The "WTPLSQL_RUN" procedure in the Test Runner is called after the DBOUT and IGNORED_LINES are determined.  An exception handler is used in the WTPLSQL package to catch any exceptions raised from a Test Runner Package.  Results from assertions are immediately stored in a Nested Table in the WTPLSQL package.  After the Test Runner completes execution, the results are transfered into temporary tables.  Additionaly, the WTPLSQL.test_all procedure will locate all Test Runner packages (containing the WTPLSQL_RUN procedure) and execute them with the WTPLSQL.test_run procedure.
