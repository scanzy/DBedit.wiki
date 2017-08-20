# DBedit Documentation

## DBedit design

DBedit can store data about some **entities** and how they are linked to each other.
Entities are divided into **entitytypes**, for example _people_ or _computer_.

Every entity has its data, for example each entity of _people_ may have _name_, _surname_ and _gender_ and _computer_ may have _brand_, _model_ and _color_.

DBedit can store relationships between entities, called **links**, for example _someone_ has bought _some computer_. Every link can store its data, for example the _date of purchase_.

## DBedit configuration

DBedit reads and writes data from/to a MySQL or SQLite database, so it has to be configured properly.

Configuration data is stored in **.xml files** inside "config" folder:

- [[config.xml|Config.xml-format]] - general configuration (database credentials, language, etc.)
- [[users.xml|Users.xml-format]] - data about users (usernames, passwords, privileges, etc.)
- [[entities.xml|Entities.xml-format]] - entitytypes data (properties types, names, display and sort options, etc.)
- [[link.xml|Links.xml-format]] - linktypes data (linked entitytypes, display and sort options, etc.)

## DBedit logs

DBedit logs events in .log files inside "logs" folder, for security or debugging purposes:

- accesses.log - Stores logins (also failed logins) 
- errors.log - Stores errors messages

This log files are not needed to make DBedit work properly, so you can delete them whenever you want (however they will be created again).