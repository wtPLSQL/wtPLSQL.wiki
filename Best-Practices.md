* Use common words in Test Case names.
   * Use the word "SETUP" in Test Case names perform setup operations.
   * Use the word "TEARDOWN" in Test Case names that perform tear-down operations.
   * Use the words "Happy Path" in Test Case names that perform "happy path" tests.
   * Use the words "Sad Path" in Test Case names that perform "sad path" tests.
       * expected failure tests.
       * fault insertion tests.
* Embed a Test Runner procedure after each procedure/function in a DBOUT PACKAGE BODY.
   * Cannot embed a Test Runner in TYPE BODY or TRIGGER.
* Use conditional compilation select directive "WTPLSQL_ENABLE" in the Oracle database initialization parameter "PLSQL_CCFLAGS" to enable and disable embedded test code in all PACKAGE BODYs.
   * "WTPLSQL_ENABLE:TRUE" will enable test code.
   * "WTPLSQL_ENABLE:FALSE" will disable test code.
