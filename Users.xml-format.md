This configuration file stores data about users, with their privileges.

Each user is represented by an xml tag (tag name is username). User data is specified inside:

- `<name>`: User name
- `<surname>`: User surname
- `<pwd>`: User password

Example:
```xml
  <bob>
     <name>Bob</name>
     <surname>White</surname>
     <pwd>bob's password</pwd>
  </bob>
```

Every user tag must be placed inside one of the 3 avaliable usergroup tags: `<admins>`, `<editors>` or `<viewers>`.

Every usergroup has different privileges:

##`<admins>`
Users inside this tag have **all privileges**:

- Edit configuration (db, language)
- Manage user accounts
- Edit database entries

##`<editors>`
Users inside this tag can only **view and edit** database entries.

##`<viewers>`
Users inside this tag can **only view** database entries.


###Full example:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<root>
    <admins>
        <bob>
            <name>Bob</name>
            <surname>White</surname>
            <pwd>bob's password</pwd>
        </bob>
        <jack>
            <name>Jack</name>
            <surname>Back</surname>
            <pwd>jack's password</pwd>
        </jack>

        ... [other admins here]     

    </admins>
    <editors>
        <al>
            <name>Al</name>
            <surname>Green</surname>
            <pwd>al's password</pwd>
        </al>

        ... [other editors here]

    </editors>
    <viewers>
        <joe>
            <name>Joe</name>
            <surname>Black</surname>
            <pwd>joe's password</pwd>
        </joe>

        ... [other viewers here]

    </viewers>
</root>
```