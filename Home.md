### New Features
* Split functionality into core and add-ons.
* Include code coverage in core.
* Functional ad-hoc assertion (outside of Test Suite).
* Simplified repository
* Defined upgrade path from latest v2
* PL/SQL driven testing.
* Unit testing non-package objects like table triggers

### Features Being Removed

* **utPLSQL V2 Functionality** - Move V2 functionality into an add-on.
* **Required “prefixes” on names** - Prefixes can optionally be defined.  Prefixes will limit test cases to those with the prefix.
* **Required setup and teardown procedures** - Setup and teardown procedures can be used if prefixes are defined.  The "per method setup" parameter is also available to control startup and teardown timing.
* **Pre­setup of TestSuite/TestCase configuration** - Pre­setup of TestSuite/TestCase configuration would/could be an option in an add-on.  The core would not have provisions for any kind of presetup.  All core configuration is done in the PL/SQL package that drives each TestSuite, or as a wtplsql.run procedure parameter.
* **Compatibility with older Oracle database versions** - Current releases of wtPLSQL should support the oldest available database version from Oracle. That would limit current compatibility to Oracle XE 11gR2. 
  * Any testing of features beyond those capabilities would/could be available in "add-ons".
  * Current releases of wtPLSQL should support all editions.. enterprise, standard and XE.
* **Single step installation** - Replace the very complex installation script with simpler scripts.  Each add-on has it's own installation requiring multiple installation steps. (Simplicity over convenience)
