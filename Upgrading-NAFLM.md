## Files to keep from existing installs
* **settings.php**
This file has your install specific settings, of special note is **MySQL database settings**, without these being copied over exactly the same, your install will not be able to access the database.

* **settings_modules**
Module control, in most instances there is no need to keep this, but check you have no changes to the defaults here.

* **localsettings\settings_x.php** (e.g. settings_3.php)
This is your league specific settings including front page layout. Do not copy over the file you are using.

* **css\stylesheetX.css** (e.g. stylesheet6.css or stylesheetredblack.css)
Check which theme you are using. Rename to stylesheet{New Name}.css (e.g. stylesheetnaflm.css). Select in the Admin -> League Preferences Administration page for all leagues that us it.

* **images\Any modified files**
Check no images are custom to your league. Ensure you keep any that are.