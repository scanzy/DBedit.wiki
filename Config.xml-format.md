This configuration files stores data about database and general settings like language.

Example:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<root>
    <DB>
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

##Required tags

###`<DB>` 
Host, name, and credentials for database to connect to.

###`<global><appname>` 
The title of this database. This will be shown as a title in every page (also in login page).

##Optional tags

###`<global><landpage>`
By default (without tag or with tag empty) users are redirected to Dashboard page after login.

You can set _mytype_ to be redirected to _mytype_ entries list page after login, where _mytype_ is some entitytype.

###`<global><lang>`
By default (without tag or with tag empty) language is auto detected (based on browser and system settings), then page is translated with data from json files from locales folder.

You can set _mylang_ to translate pages using data from _mylang_.json file in locales folder. 