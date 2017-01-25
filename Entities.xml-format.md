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

###`<displayname>`
###`<displayone>`
###`<alias>`
###`<table>`
###`<columns>`
###`<description>`
###`<badgesize>`
###`<showcount>`
###`<orderby>`
###`<searchminrows>`
###`<searchhint>`
###`<emptysethint>`
###`<random>`
###`<add>`
###`<new>`
###`<edit>`
###`<hidelinkboxes>`
###`<defaultlinked>`