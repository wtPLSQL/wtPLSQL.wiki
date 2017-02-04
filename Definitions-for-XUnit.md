These definitions were taken from [Xunit at Wikipedia](https://en.wikipedia.org/wiki/XUnit).  They include minor editing for clarification.

### Test runner
An executable program that runs tests implemented using an xUnit framework and reports the test results.
### Test case
The most elemental class. All unit tests are inherited from here.
### Test fixtures
Also known as a test context. The set of preconditions or state needed to run a test. The developer should set up a known good state before the tests, and return to the original state after the tests.
### Test suites
Set of tests that all share the same test fixture. The order of the tests shouldn't matter.
### Test execution
The execution of an individual unit test including:
* Setup - First, we should prepare our 'world' to make an isolated environment for testing
* Body of test - Here we make all the tests
* Teardown - At the end, whether we succeed or fail, we should clean up our 'world' to not disturb other tests or code.

The setup and teardown serve to initialize and clean up test fixtures.
### Test result formatter
Produces results in one or more output formats. In addition to a plain, human-readable format, there is often a test result formatter that produces XML output. The XML test result format originated with JUnit but is also used by some other xUnit testing frameworks, for instance build tools such as Jenkins and Atlassian Bamboo.
### Assertions
A function or macro that verifies the behavior (or the state) of the unit under test. Usually an assertion expresses a logical condition that is true for results expected in a correctly running system under test (SUT). Failure of an assertion typically throws an exception, aborting the execution of the current test.
