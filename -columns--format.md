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

#Column prototype

###`<displayname>`
###`<type>`
###`<allowempty>`
###`<unique>`
###`<showinlist>` (only for entities.xml)

#Column data types


##String

##Text

##Select

##Bool

##Date

##Int