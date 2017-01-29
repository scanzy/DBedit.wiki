Data about linking database tables is stored in this configuration file.

Each entry inside `<root>` is a **linktype**, which stores informations to read data from database about some link between two entities. Linktype name is tag name

Example:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<root>
    <peoplepayments>
        ... [details of linktype between people and payments]
    </peoplepayments>

    <peoplecertificates>
        ... [details of linktype between people and certificates]
    </peoplecertificates>

    ... [other linktypes here]

</root>
```

#Linktype prototype

##Required tags

###`<displayname>`

##Optional tags