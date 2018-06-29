### Pre-Release Checklist
Use minimum environment for testing (OracleXE 11g)
* Update RELEASE_NOTES.txt Notes ("/src/core" folder)
   * Review file changes
      * git diff --name-only V1.0.0
      * https://github.com/DDieterich/wtPLSQL/compare/V1.0.0...master
   * Capture changes needed for upgrade script
* Review installation ("src/core" folder)
   * Confirm test_all.sql results
   * Set test_allO.LST
   * Confirm uninstall.sql
   * set uninstallO.LST
   * Confirm install.sql
   * Set installO.LST
* Confirm [Demo Release](Release-Procedures-Demo)
* Create upgrade ("src/core/upgrade/V?.?.?_to_Current" folder)
   * Review file changes from RELEASE_NOTES.txt
      * git diff --name-only V1.0.0
      * https://github.com/DDieterich/wtPLSQL/compare/V1.0.0...master
   * Review and confirm downgrade works
   * Recheck test_all.sql against previous test_allO.LST
   * Review and confirm upgrade works
   * Recheck test_all.sql against current test_allO.LST
* Review README.txt and RELEASE_NOTES.txt ("src" folder)
* Update Documentation
   * Review Markdown files in "docs" and "docs/demo" folder
   * Run "md-to-htm.bat" in "docs" and "docs/demo" folder
* Update Call_Tree_Diagrams
* Update ER Diagram (SQL*Developer) in "docs/core" folder
   * File --> Data Modeler --> Import --> Data Dictionary
   * wtp@XE, Next
   * WTP, Next
   * Select all Tables, Next
   * Finish
   * Close View Log
   * Right Click, View Details --> PK, FK, UK Columns Only
   * Right Click, Layout --> Resize Objects to Visible
   * Right Click, Layout --> Auto Layout --> Layout 3
   * Move Tables until all feet point down
   * File --> Data Modeler --> Print Diagram --> To PDF File
   * wtPLSQL/docs/core/ER_Diagrams.pdf, Save
* Generate DB Docs (SQL*Developer) in "docs/core" folder
   * (Delete all files in wtPLSQL/docs/core/DBDocs)
   * Connections --> Right Click on Schema --> Generate DB Doc...
   * Set Output Directory wtPLSQL/docs/core/DBDocs
   * Selected Columns: SEQUENCE, TABLE, PACKAGE, PACKAGE BODY
* Review wiki and update Compatibility page

### Release
[GitHub Help Creating Releases](https://help.github.com/articles/creating-releases/)
* Zip the "src" directory and put in "releases" directory
* Commit/Push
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
