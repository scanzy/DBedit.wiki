Each property of an entitytype (for example _name_, _age_, _address_) has its column in tables (mapped with some column in database table). 

Each column is represented by an xml tag (tag name is **database column name**). Additional information about column is specified inside. 
Every tag representing a column must be inside the `<columns>` tag.

Example:

```xml

<columns>
   <name>
      ... [informations about column 'name']     
   </name>
   <surname>
      ... [informations about column 'surname']     
   </surname>

   ... [other columns here]

</columns>
```

Note: setting wrong column names would cause **server errors**, so the entire application may not work.

#Column prototype

##Required tags

###`<displayname>`
Name for this column, to be displayed in table headings.

Example: `<displayname>Age</displayname>`

###`<type>`
Data type of this column. Avaliable types:

- [string](#String)
- [text](#Text)
- [int](#Int)
- [bool](#Bool)
- [date](#Date)
- [select](#Select)

Note: setting wrong column types would cause **server errors**, so the entire application may not work.

Example: `<type>text</type>`

##Optional tags

###`<allowempty>`
Default: true

Set to false: empty or null values for this column won't be accepted. 

It's recommended to set this tag to _false_ for database columns with **NOT NULL** constraint.

Example: `<allowempty>false</allowempty>`

###`<unique>`
Default: false

Set to true: duplicate values for this column won't be accepted (if some other entity has the same value for that column).

It's recommended to set this tag to _true_ for database columns with **UNIQUE** constraint.

Example: `<unique>true</unique>`

###`<showinlist>` 
Default: true

This tag can be used **only for entities.xml** and only if **defaultlinked is not set**.

Hides this column from entities table: this column will be displayed only in details page.
It's **not** recommended to set this tag to _false_ for columns with **important data**, like _name_.

Example: `<unique>false</unique>`

#Column data types

##String

##Text

##Int

##Bool

##Date

##Select
