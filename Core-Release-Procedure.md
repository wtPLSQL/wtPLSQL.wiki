### Pre-Release Checklist
* Review installation
   * Confirm test_all.sql results
   * Set test_allO.LST
   * Confirm uninstall.sql
   * set uninstallO.LST
   * Confirm install.sql
   * Set installO.LST
* Review upgrade/downgrade
   * Review file changes (get diff --name-only V1.0.0)
   * Review and confirm downgrade works
   * Recheck test_all.sql against previous test_allO.LST
   * Review and confirm upgrade works
   * Recheck test_all.sql against current test_allO.LST
* Review README.txt
* Zip the "src" directory and put in "releases" directory
* Review "docs" folder
* Generate DB Docs (SQL*Developer)
   * Connections --> Right Click on Schema --> Generate DB Doc...
   * Set Output Directory
   * Selected Columns: SEQUENCE, TABLE, PACKAGE, PACKAGE BODY
* Review wiki and update Compatibility

### Release
[GitHub Help Creating Releases](https://help.github.com/articles/creating-releases/)
* Go to [Releases](https://github.com/DDieterich/wtPLSQL/releases)
* Draft a new release
* Enter version number
* Select a branch (Master)
* Enter a title and description
* Drag and drop the Zip file of "src"
* Publish release

### Post-Release Tasks
* Update WT_VERSION Table - After each release, update the version data in WT_VERSION.tab to the next major release.
* Update Projects
* Create new branch (git checkout -b V1.0.0 1.0.0)
