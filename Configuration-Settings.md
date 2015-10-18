Here are some things to note:
* Any setting name in _italics_ is optional and not required.
* Any setting with a default value is inherently optional, but still essentially required from a coding sense.

## Azure DocumentDB Module Settings
### Event Store Settings
|Setting Name|Purpose|Default Value|
| ------------ | --------------- | --------------- | ----- |
|Cqrs.EventStore.Azure.DocumentDb.Url|The url of the database in Azure DocumentDB to use for the **event store**||
|Cqrs.EventStore.Azure.DocumentDb.AuthorisationKey|The authorisation/authorization key of the database in Azure DocumentDB to use for the **event store**||
|Cqrs.EventStore.Azure.DocumentDb.DatabaseName|The name of the database in Azure DocumentDB to use for the **event store**|CqrsEventStore|
|Cqrs.EventStore.Azure.DocumentDb.CollectionName|The name of the collect in the above database in Azure DocumentDB to use for the **event store**|CqrsEventStore|

### Data Store Settings
|Setting Name|Purpose|Default Value|
| ------------ | --------------- | --------------- | ----- |
|Cqrs.Azure.DocumentDb.Url|The url of the database in Azure DocumentDB to use for the **data store**||
|Cqrs.Azure.DocumentDb.AuthorisationKey|The authorisation/authorization key of the database in Azure DocumentDB to use for the **data store**||
|Cqrs.Azure.DocumentDb.DatabaseName|The name of the database in Azure DocumentDB to use for the **data store**|CqrsStore|
|Cqrs.Azure.DocumentDb.CollectionName|The name of the collect in the above database in Azure DocumentDB to use for the **data store**|CqrsDataStore|