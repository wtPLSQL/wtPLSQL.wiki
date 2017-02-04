### DOUT
Database Object Under Test.  Name of the database object being tested.
### Assertion
Simple PASS/FAIL test.
### TestCase
Collection of Assertions within a PL/SQL package procedure.  Other software included in each TestCase include setup, teardown, and intermediate setups (Test Fixtures).  Assertions are part of the procedure execution.  Each TestCase is custom written.
### TestSuite
Collection of TestCases with a common DOUT within a PL/SQL package.  TestCases are executed in alphanumeric order.  Each TestSuite is custom written.
### Test runner
The UTPLSQL.run procedure installed as part of the utPLSQL software.
### Test Package
Synonymous with Test Suite. This is the PL/SQL package that is run by the Test Runner "UTPLSQL.run".  The name of the Test Suite is taken from the name of this package.
