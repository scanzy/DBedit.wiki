This configuration files stores data about database and general settings like language.

Example:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<root>
    <DB>
        <driver>mysql</driver>
        <host>localhost</host>
        <name>dbedit</name>
        <user>user</user>
        <pwd></pwd>
    </DB>
    <global>
        <appname>Super cool DB!</appname>
        <landpage>people</landpage>
        <lang>it-IT</lang>
    </global>
</root>
```

## `<DB>`
Use `mysql` or `sqlite` in `<driver>` tag to select the driver you want to use.

### MySQL
Host (ip or host name), db name, and credentials for MySQL database to connect to.

Optional: port

### SQLite
Path to database file (relative to the app root). Example: `<file>directory/database.sqlite</file>`

## `<global><appname>` 
The title of this database. This will be shown as a title in every page (also in login page).

### `<global><landpage>`
OPTIONAL. Users are redirected to Dashboard page after login by default.

You can set _mytype_ to be redirected to _mytype_ entries list page after login, where _mytype_ is some entitytype.

### `<global><lang>`
OPTIONAL. Language is auto detected by default (based on browser and system settings)

Pages are translated with data from json files from locales folder.
You can set _mylang_ to translate pages in the specified language. 