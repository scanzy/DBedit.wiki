Each column tag (see [[Columns tag format|Columns-tag-format]]) **must** have the `<type>` tag.

Avaliable types:

- [string](#string)
- [text](#text)
- [int](#int)
- [bool](#bool)
- [date](#date)
- [select](#select)

# String
Short text (single line), recommended for names, addresses, alphanumeric codes. 

Column type in database: **varchar**

### `<length>`
You **must** specify maximum string length (max number or characters in string), we recommend using the same value set in corresponding database column.

Example: `<length>40</length>`

# Text
Long multiline text, recommended for descriptions, notes

Column type in database: **text** 

### `<length>`
This tag is required. See [String](#string)

# Int
Integer number, recommended for ages, years, ids

Column type in database: **int** 

### `<length>`
You **must** specify maximum int field length (max bytes used for number), we recommend using the same size set in corresponding database column.

The max/min allowed values are `+/- 2^(length*8 - 1)`

Examples: 

- `<length>1</length>` max/min values `+/- 128`
- `<length>2</length>` max/min values `+/- 32768`
- `<length>3</length>` max/min values `+/- 8388608`
- `<length>4</length>` max/min values `+/- 2147483648`

### `<min> / <max>`
Optional tags. With these you can specify custom minimum or maximum values.

Default: min/max from `<length>` will be used

Full example:

```xml
<columns>
   <age>
       <displayname>Age</displayname>
       <type>int</type>
       <length>1</length>
       <max>100</max>
       <min>0</min>
       <allowempty>false</allowempty>
       <unique>false</unique>
   </age>

   ...
</columns>
```

# Bool
Boolean value (true or false), recommended for status flags (payed/not payed)

Column type in database: **tinyint** (int with length 1)

## `<on> / <off>`
Required tags to specify text and style for _true_ (on) and _false (off) options.

### `<text>`
Required tag to set the displayname of the option inside this tag.

Example: `<on><text>Yes</text></on>`

### `<style>`
Optional tag. Used to set some background color to options. Avaliable colors:

- grey:  ` <style>default</style>`
- blue:   `<style>primary</style>`
- cyan:   `<style>info</style>`
- green:  `<style>success</style>`
- yellow: `<style>warning</style>`
- red:    `<style>danger</style>`

Full example:

```xml
<ismember>
    <displayname>Is a member</displayname>
    <shortname>Is&lt;br/&gt;member</shortname>
    <type>bool</type>
    <on>
        <text>Yes</text>
        <style>success</style>
    </on>
    <off>
        <text>No</text>
        <style>danger</style>
    </off>
    <allowempty>false</allowempty>
    <unique>false</unique>
    <showinlist>true</showinlist>
</ismember>
```

# Date
Date value, with day, month and year (4 digits). This type has not some extra tags.

Column type in database: **date**

# Select
Selectable value from a pre-defined set, recommended for categories (eg. Manager, Director, Customer)

Column type in database: **varchar**

## `<options>`
Required tag: place options tags (tag name is option name) inside this. 

Example:

```xml
<options>
    <manager>
        ... [info about manager option]
    </manager>
    <director>
        ... [info about director option]
    </director>
    <customer>
        ... [info about customer option]
    </customer>
    
    ... [other options here]
</options>
```

To set text and style, use the same syntax as [Bool](#bool), with `<text>` and `<style>`.

Example:

```xml
<manager>
    <text>Manager</text>
    <style>primary</style>
</manager>
```

Option values will be **sorted alphabetically** (using option name, not text). If you want them to be sorted in a different way, you can set your custom order with numbers in option tag, after _ (like below).

```xml
<options>
    <manager_1>
        ... 
    </manager_1>
    <director_2>
        ...
    </director_2>
    <customer_3>
        ... 
    </customer_3>
    
    ... 
</options>
```

If you have more than 10 options, make sure every options has the same amount of digits, so use 01, 02, etc.

# Full example

```xml
        <columns>
            <name>
                <displayname>Name</displayname>
                <type>string</type>
                <length>20</length>
                <allowempty>false</allowempty>
                <unique>false</unique>
            </name>
            <surname>
                <displayname>Surname</displayname>
                <type>string</type>
                <length>20</length>
                <allowempty>false</allowempty>
                <unique>false</unique>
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
            </cardnumber>
            <birth>
                <displayname>Date of birth</displayname>
                <type>date</type>
                <allowempty>true</allowempty>
                <unique>false</unique>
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
            </role>
            <about>
                <displayname>About</displayname>
                <type>text</type>
                <length>2000</length>
                <allowempty>true</allowempty>
                <unique>false</unique>
            </about>
        </columns>
```