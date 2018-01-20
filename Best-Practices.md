* Embed Test Runner procedures at the end of DBOUT packages.
* Use conditional compilation select directive "WTPLSQL_ENABLE" in the Oracle database initialization parameter "PLSQL_CCFLAGS" to enable and disable test code in PL/SQL executables.  "WTPLSQL_ENABLE:TRUE" will enable test code. 
 "WTPLSQL_ENABLE:FALSE" will disable test code.
* Use the word "setup" in the names of procedures that perform setup operations.
* Use the word "teardown" in the names of procedures that perform tear-down operations.
* Use individual procedures to run test cases.  Wrap those procedures with an exception handler to continue with the next test case if an exception is raised.
