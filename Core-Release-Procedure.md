### Pre-Release Checklist
* Confirm test_all.sql results
* Set test_allO.LST
* Confirm uninstall.sql
* set uninstallO.LST
* Confirm install.sql
* Set installO.LST
* Confirm downgrade works
* Confirm upgrade works
* Recheck test_all.sql against test_allO.LST
* Review README.txt
* Generate DB Docs
   * `alter session set PLSQL_CCFLAGS = 'WTPLSQL_SELFTEST:FALSE';`
   * `execute DBMS_UTILITY.compile_schema(USER, TRUE);`
   * Oracle SQL Developer: Connections --> Right Click on Schema --> Generate DB Doc...
      * SEQUENCE
      * TABLE
      * PACKAGE
      * PACKAGE BODY
* Review wiki and update Compatibility
* Review "docs" folder

## Release Procedure

### Confirm Pre-Release CheckList Complete

### Do some Git Stuff Here

### Update WT_VERSION Table
After each release, update the version data in WT_VERSION.tab to the next major release.
