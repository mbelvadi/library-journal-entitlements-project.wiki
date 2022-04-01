Basic steps:

* Get latest release `zip`
* unzip new release into a temporary directory
* copy all stateful files (ljep.db, admin.db, PAR-files) into the temporary directory
* move/rename old release directory to a different name to keep as a backup
* move/rename new release directory to the old directory's original name
* Ensure working