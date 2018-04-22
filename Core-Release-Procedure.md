### Pre-Release Checklist
* Confirm test_all.sql results
* Set test_allO.LST
* Confirm uninstall.sql
* set uninstallO.LST
* Confirm install.sql
* Set installO.LST
* Review file changes (get diff --name-only V1.0.0)
* Review and confirm downgrade works
* Review and confirm upgrade works
* Recheck test_all.sql against test_allO.LST
* Review README.txt
* Generate DB Docs (SQL*Developer)
   * Connections --> Right Click on Schema --> Generate DB Doc...
   * Set Output Directory
   * Selected Columns: SEQUENCE, TABLE, PACKAGE, PACKAGE BODY
* Review wiki and update Compatibility
* Review "docs" folder
* Zip the "src" directory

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
