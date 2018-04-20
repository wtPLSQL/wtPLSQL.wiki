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
* Generate DB Docs
   * `alter system set PLSQL_CCFLAGS = 'WTPLSQL_SELFTEST:FALSE';`
   * `execute DBMS_UTIL.compile(USER);`
   * Oracle SQL Developer: Connections --> Right Click on Schema --> Generate DB Doc...
* Review README.txt
* Review "docs" folder
* Review wiki and update Compatibility

## Release Procedure

### Confirm Pre-Release CheckList Complete

### Do some Git Stuff Here

### Update WT_VERSION Table
After each release, update the version data in WT_VERSION.tab to the next major release.
