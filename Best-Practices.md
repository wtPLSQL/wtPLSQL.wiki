* Embed Test Runner procedures at the end of DBOUT packages.
* Use "PLSQL_CCFLAGS" "WTPLSQL_ENABLE:TRUE" and "WTPLSQL_ENABLE:FALSE" conditional compilation select directives to remove Test Runner procedures from production executable.
* Use the word "setup" in the names of procedures that peform setup operations.
* Use the word "teardown" in the names of procedures that peform teardown operations.
* Use individual procedures to run test cases.  Wrap those procedures with an exception handler to continue with the next test case if an exception is raised.
* Create a "testcase" variable and pass it to each assertion within the same test case.