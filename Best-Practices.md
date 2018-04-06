* Place the "WTPLSQL_RUN" procedure at the end of a package body. This allows the procedure call any procedure/function in the package.
* Place the "--% WTPLSQL SET DBOUT" annotation next to the WTPLSQL_RUN procedure definition in the package body.
   * Ex: "procedure WTPLSQL_RUN  --% WTPLSQL SET DBOUT "MY_PACKAGE" %--"
* Separate "setup" and "teardown" steps into their own Test Cases.
* Use words consistently in Test Case names.
   * Use the word "Setup" in Test Case names perform setup operations.
   * Use the word "Teardown" in Test Case names that perform tear-down operations.
   * Use the words "Happy Path" in Test Case names that perform "happy path" tests.
   * Use the words "Sad Path" in Test Case names that perform "sad path" tests.
      * expected failure testing.
      * fault insertion testing.
* Embed a Test Runner procedure after each procedure/function in a DBOUT PACKAGE BODY.
   * Cannot embed a Test Runner in TYPE BODY or TRIGGER.
* Use conditional compilation select directive "WTPLSQL_ENABLE" in the Oracle database initialization parameter "PLSQL_CCFLAGS" to enable and disable embedded test code in all PACKAGE BODYs.
   * "WTPLSQL_ENABLE:TRUE" will enable test code.
   * "WTPLSQL_ENABLE:FALSE" will disable test code.
* Use consistent embedded test code being markers and end markers. These examples will setup conditional compiling and annotate lines of code to be excluded from code coverage calculations.
   * Ex: "$IF $$WTPLSQL_SELFTEST  ------%WTPLSQL_begin_ignore_lines%------
   * Ex: "$THEN"
   * Ex: "$END  ----------------%WTPLSQL_end_ignore_lines%----------------
* Keep embedded test code indented between the test code markers
* Add WTPLSQL markers every 10-15 lines in an embedded procedure. This helps identify a long embedded test procedure while scrolling through source code.
   * Ex: "--------------------------------------  WTPLSQL Testing --"