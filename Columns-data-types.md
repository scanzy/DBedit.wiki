Each column tag (see [[Columns tag format|Columns-tag-format]]) **must** have the `<type>` tag.

Avaliable types:

- [string](#string)
- [text](#text)
- [int](#int)
- [bool](#bool)
- [date](#date)
- [select](#select)

#String
Short text (single line), recommended for names, addresses, alphanumeric codes. 

Column type in database: **varchar**

###`<length>`
You **must** specify maximum string length (max number or characters in string), we recommend using the same value set in corresponding database column.

Example: `<length>40</length>`

#Text
Long multiline text, recommended for descriptions, notes

Column type in database: **text** 

###`<length>`
This tag is required. See [String](#string)

#Int
Integer number, recommended for ages, years, ids

Column type in database: **int** 

###`<length>`
You **must** specify maximum int field length (max bytes used for number), we recommend using the same size set in corresponding database column.

The max/min allowed values are `+/- 2^(length*8 - 1)`

Examples: 

- `<length>1</length>` max/min values `+/- 128`
- `<length>2</length>` max/min values `+/- 32768`
- `<length>3</length>` max/min values `+/- 8388608`
- `<length>4</length>` max/min values `+/- 2147483648`

###`<min> / <max>`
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

#Bool
Boolean value (true or false), recommended for status flags (payed/not payed)

Column type in database: **tinyint** (int with length 1)

##`<on> / <off>`
Required tags to specify text and style for _true_ (on) and _false (off) options.

###`<text>`

###`<style>`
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

#Date
Date value, with day, month and year (4 digits). This type has not some extra tags.

Column type in database: **date**

#Select
Selectable value from a pre-defined set, recommended for categories (eg. Manager, Director, Customer)

Column type in database: **varchar**

##`<options>`
Required tag to specify options to select.