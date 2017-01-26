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
Name for this column, to be displayed as label in new/edit form.

Example: `<displayname>Age</displayname>`

###`<type>`
Data type of this column. Avaliable types:

- [string](#string)
- [text](#text)
- [int](#int)
- [bool](#bool)
- [date](#date)
- [select](#select)

Note: setting wrong column types would cause **server errors**, so the entire application may not work.

Example: `<type>text</type>`

##Optional tags

###`<shortname>`
Default: [same as displayname]

Short column name displayed in table headings. You can use abbreviations to save space, so you can have more columns.

Example: `<shortname>Card no.</shortname>`

To add a **line break** you can use `"&lt;br/&gt;"`, this will be converted to `<br/>` in html.

Example: `<shortname>Card&lt;br/&gt;no.</shortname>`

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


#Full example

```xml
       <columns>
            <name>
                <displayname>Name</displayname>
                <type>string</type>
                <length>20</length>
                <allowempty>false</allowempty>
                <unique>false</unique>
                <showinlist>true</showinlist>
            </name>
            <gender>
                <displayname>Gender</displayname>
                <type>select</type>
                <options>
                    <male>
                        <text>Male</text>
                    </male>
                    <female>
                        <text>Female</text>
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
                <length>20</length>
                <allowempty>false</allowempty>
                <unique>true</unique>
                <min>0</min>
                <max>1000</max>
                <showinlist>true</showinlist>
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
                    </manager_1>
                    <submanager_2>
                        <text>Submanager</text>
                    </submanager_2>
                    <employee_3>
                        <text>Employee</text>
                    </employee_3>
                    <customer_4>
                        <text>Customer</text>
                    </customer_4>
                    <homeless_5>
                        <text>Homeless</text>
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
            <moreinfo>
                <displayname>More info</displayname>
                <type>text</type>
                <length>2000</length>
                <allowempty>true</allowempty>
                <unique>false</unique>
                <showinlist>false</showinlist>
            </moreinfo>
        </columns>