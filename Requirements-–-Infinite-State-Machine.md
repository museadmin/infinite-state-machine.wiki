Introduction
======

The raison d'etre of the infinite state machine is its inherent flexibility and ability to express many different kinds of functionality with a minimum amount of development required by the adoptee. The requirements detailed below therefor are heavily biased towards RAD support and convention over configuration. 

Infinite State Machine (Core)
------
The core of the ISM requires the following characteristics:

|ID|Requirement|
|---|---|
|ISMC-1|Import Action Packs – both from a centralised source like Apache Maven Repository and also user defined AP's that express the functionality required by the user's own project.|
|ISMC-2|Support for multiple control databases via a data access layer. Defaults being SqlLite3, MySql and Postgres. This to allow the ISM to assume the role of either a small local controller on a device with a small footprint and limited resources, or to adopt the role of a centralised controller supporting multiple concurrent connections from possibly thousands of other ISM's operating in a distributed network such as the internet.|
|ISMC-3|Must be implemented as a Java object that can be easily imported into a user's project from the centralised Apache Maven repository.|
|ISMC-4|Support for a JSON definition of tables required by an action pack. Conventional libraries for creating tables using convention over configuration by definition require a *conventional* table, such as a *users* or *customers* etc. While developers of action packs will want to define their own tables, that can be transparently rendered by the DAL in the underlying RDBMS in use, regardless of its schema syntax.|
|ISMC-5|In addition to being able to create tables, developers will then want to load standing data into them in order to express the state of their own actions.|

Infinite State Machine (Action Packs)
------
ISM Action Packs require the following characteristics:

|ID|Requirement|
|---|---|
|ISMAP-1|All actions within an action pack will implement a Java Interface that dictates that each must have a public *execute* method.|
|ISMAP-2|Each action will extend the ISM common library functions that allow it to interact with the underlying control database.|
|ISMAP-3|Each action will confirm that it is enabled before executing.|

Infinite State Machine (Common)
------
ISM common library will be the source of all common action methods that allow that action to interact with the core and the underlying control database: