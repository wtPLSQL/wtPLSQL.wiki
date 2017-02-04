These definitions are based around the JUnit XML for Jenkins requirement.  There is some translating required as the Oracle database is relational, not object oriented.  Additionally, the Jenkins XML specification has some nuances that are not obvious.
[How Jenkins CI Parses and Displays JUnit Output](http://nelsonwells.net/2012/09/how-jenkins-ci-parses-and-displays-junit-output/)
[Jenkins vs JUnit XML Format](https://pzolee.blogs.balabit.com/2012/11/jenkins-vs-junit-xml-format/)

### Class
Java Unit Under Tested (UUT).  In the Oracle database, this equates to a database object
### Package
Collection of Classes.  In the Oracle database, this equates to a database schema.
### Assertion
Simple PASS/FAIL test.
### TestCase
Collection of Assertions with a common Class.
### TestSuite
Collection of TestCases.