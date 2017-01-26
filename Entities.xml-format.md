Data about main database tables is stored in this configuration file.

Each entry inside `<root>` is an **entitytype**, which stores informations to read data about some type from database (table, columns, display options). Entitytype name is tag name

Example:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<root>
    <people>
        ... [details of entitytype people]
    </people>

    <payments>
        ... [details of entitytype payments]
    </payments>

    ... [other entitytypes here]

</root>
```

#Entitytype prototype

##Required tags

###`<displayname>`
Name (plural) for entities of this type, this will be displayed in Dashboard and as a title in entities list. 

Example: `<displayname>People</displayname>`

###`<displayone>`
Name (singular) for entities of this type, this will be displayed in table headings. 

Example: `<displayone>Person</displayone>`

###`<description>`
Default: [empty]

Description of this entitytype, displayed in Dashboard, under displayname.

Example: `<description>All information and details about people</description>`

###`<table>`
Database table used to store entries of this entitytype. 

Note: wrong table names would cause **server errors**, so the entire application may not work.

Example: `<table>People</table>`

###`<columns>`
List of columns to be read from database. See below for more info

###`<alias>`
Used to get entities display names. Just write column names inside **% %**, for each entity every %_column-name_% will be replaced with entity data.

Example: `<alias>%name% %surname%</alias>` 

So with `name = "John"`, `surname = "Smith"`

Alias would be `"John Smith"`

###`<badgesize>`
Default: 1

Size of badge for this entitytype in Dashboard. 1 = small, 2 = medium, 3 = large.

Example: `<badgesize>2<badgesize>`

###`<showcount>`
Default: false

If set to true, displays entities count (of this entitytype) in Dashboard.

Example: `<showcount>true</showcount>`

###`<orderby>`
Used to automaticly sort table when displaying entities. 

Column name must be specified in `<column>` tag. You can set reverse sorting with _true_ or _false_ in `<reverse>` tag.

However data can still be custom sorted clicking on some table column header.

Example:

```xml
   <orderby>
       <column>surname</column>
       <reverse>false</reverse>
   </orderby>
````

###`<searchminrows>`
Default: 5

Required number of entities (of this type) to show search textbox, so if there are a few enties there are no useless fields. 

Special values: 0 = always show search texbox, [empty] = search box disabled

Example: `<searchminrows>10</searchminrows>`

###`<searchhint>`
###`<emptysethint>`
###`<random>`
###`<add>`
###`<new>`
###`<edit>`
###`<hidelinkboxes>`
###`<defaultlinked>`