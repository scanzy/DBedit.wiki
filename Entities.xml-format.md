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

###`<table>`
Database table used to store entries of this entitytype. 

Note: wrong table names would cause **server errors**, so the entire application may not work.

Example: `<table>People</table>`

###`<columns>`
List of columns to be read from database. See [[Columns tag format|Columns-tag-format]] for more info

###`<alias>`
Used to get entities display names. Just write column names inside **% %**, for each entity every %_column-name_% will be replaced with entity data.

Example: `<alias>%name% %surname%</alias>` 

So with `name = "John"`, `surname = "Smith"`

Alias would be `"John Smith"`

##Optional tags

###`<description>`
Default: [empty]

Description of this entitytype, displayed in Dashboard, under displayname.

Example: `<description>All information and details about people</description>`

###`<badgesize>`
Default: 1

Size of badge for this entitytype in Dashboard. 1 = small, 2 = medium, 3 = large.

Example: `<badgesize>2<badgesize>`

###`<showcount>`
Default: false

Set to _true_: Displays entities count (of this entitytype) in Dashboard.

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
Default: [not set]

Hint displayed inside search textbox. If not set `"Search..."` will be displayed.

Example: `<searchhint>Search people...</searchhint>`

###`<emptysethint>`
Default: [not set]

Hint displayed if there are no entities of this types. If not set `"There are currently no items."` will be displayed.

Example: `<emptysethint>There are no people at the moment</emptysethint>`

###`<random>`
Default: 0

Number of small badges with aliases of random entities of this type (used as an example) displayed in Dashboard.

Example: `<random>3<random>`

###`<add>`
Default: [not set]

Text displayed on button to create a new entity of this type. If not set `"Add"` would be displayed.

Example: `<add>Add person</add>`

###`<new>`
Default: [not set]

Title displayed when creating a new entity of this type. If not set `"New"` would be displayed.

Example: `<add>New person</add>`

###`<edit>`
Default: [not set]

Text displayed on button to edit an entity. If not set `"Edit"` would be displayed.

Example: `<edit>Edit person data</edit>`

###`<hidelinkboxes>`
Default: false

Set to _true_: All tables with entities linked to the current one will be displayed in details page, so linkboxes to view linked entities in a different page will be hidden.

Use this option if there would be not so many linked entities, so they can be displayed together.

Example: `<hidelinkboxes>true</hidelinkboxes>`

###`<defaultlinked>`
Default: [not set]

Set to _true_: When clicking on some entity (row in tables of entities) details page will be skipped, so you will be redirected to the specified _linked-entitytype_ links page. Buttons to edit or delete entity will be displayed in rows of entities table.

Use this option if this entitytype is linked to only one another type, and if this type has not so many columns.

Since details page would be skipped, we strongly recommend **not** to use `<showinlist>false</showinlist>` inside `<columns>` for this type: you won't see these columns in any table.

Example: `<defaultlinked>people</defaultlinked>`

#Full example

```xml
<?xml version="1.0" encoding="utf-8" ?>
<root>
    <people>
        <displayname>People</displayname>
        <displayone>Person</displayone>
        <alias>%name% %surname%</alias>
        <table>People</table>   
        <columns>
            <name>
                <displayname>Name</displayname>
                <type>string</type>
                <length>20</length>
                <allowempty>false</allowempty>
                <unique>false</unique>
                <showinlist>true</showinlist>
            </name>
            <surname>
                <displayname>Surname</displayname>
                <type>string</type>
                <length>20</length>
                <allowempty>false</allowempty>
                <unique>false</unique>
                <showinlist>true</showinlist>
            </surname>
            <gender>
                <displayname>Gender</displayname>
                <type>select</type>
                <options>
                    <male>
                        <text>Male</text>
                        <style>primary</style>
                    </male>
                    <female>
                        <text>Female</text>
                        <style>danger</style>
                    </female>
                </options>
                <allowempty>false</allowempty>
                <unique>false</unique>
                <showinlist>true</showinlist>
            </gender>
            <cardnumber>
                <displayname>Card number</displayname>
                <shortname>Card no.</shortname>
                <type>int</type>
                <length>3</length>
                <allowempty>false</allowempty>
                <unique>true</unique>
                <min>0</min>
                <max>10000000</max>
                <showinlist>false</showinlist>
            </cardnumber>
            <birth>
                <displayname>Date of birth</displayname>
                <type>date</type>
                <allowempty>true</allowempty>
                <unique>false</unique>
                <showinlist>true</showinlist>
            </birth>
            <role>
                <displayname>Role</displayname>
                <type>select</type>
                <options>
                    <manager_1>
                        <text>Manager</text>
                        <style>primary</style>
                    </manager_1>
                    <submanager_2>
                        <text>Submanager</text>
                        <style>success</style>
                    </submanager_2>
                    <employee_3>
                        <text>Employee</text>
                        <style>info</style>
                    </employee_3>
                    <customer_4>
                        <text>Customer</text>
                        <style>warning</style>
                    </customer_4>
                    <homeless_5>
                        <text>Homeless</text>
                        <style>default</style>
                    </homeless_5>
                </options>
                <allowempty>false</allowempty>
                <unique>false</unique>
                <showinlist>true</showinlist>
            </role>
            <goodboy>
                <displayname>Is good boy</displayname>
                <type>bool</type>
                <on>
                    <text>Good boy</text>
                    <style>success</style>
                </on>
                <off>
                    <text>Bad boy</text>
                    <style>danger</style>
                </off>
                <allowempty>false</allowempty>
                <unique>false</unique>
                <showinlist>false</showinlist>
            </goodboy>
        </columns>
        <description>People and data about them</description>
        <badgesize>3</badgesize>
        <showcount>true</showcount>
        <orderby>
            <column>surname</column>
            <reverse>false</reverse>
        </orderby>
        <searchminrows>1</searchminrows>
        <searchhint>Search people...</searchhint>
        <emptysethint>There are no people at the moment.</emptysethint>
        <random>2</random>
        <add>Add person</add>
        <new>New person</new>
        <edit>Edit person</edit>
        <hidelinkboxes>true</hidelinkboxes>
    </people>
    <payments>
        <displayname>Payments</displayname>
        <displayone>Payment</displayone>
        <alias>%subject%</alias>
        <table>Payments</table>
        <columns>
            <subject>
                <displayname>Subject</displayname>
                <type>string</type>
                <length>100</length>
                <allowempty>false</allowempty>
                <unique>true</unique>
                <showinlist>true</showinlist>
            </subject>
        </columns>
        <description>Payments with many details.</description>
        <badgesize>1</badgesize>
        <showcount>false</showcount>
        <searchminrows>5</searchminrows>
        <searchhint>Search payments...</searchhint>
        <emptysethint>There are no payments at the moment.</emptysethint>
        <random>3</random>
        <add>Add payment</add>
        <new>New payment</new>
        <edit>Edit payment</edit>
        <defaultlinked>people</defaultlinked>
    </payments>
</root>
```