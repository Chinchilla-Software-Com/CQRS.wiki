Here are some things to note:
* Any setting name in _italics_ is optional and not required.
* Any setting with a default value is inherently optional, but still essentially required from a coding sense.

## Azure Service Bus Module Settings
### Command Bus Settings
|Setting Name|Purpose|Default Value|
| ------------ | --------------- | --------------- | ----- |
|Cqrs.Azure.CommandBus.ConnectionString|The connection string of the namespace in Azure to use for the sending and receiving commands on.||
|Cqrs.Azure.CommandBus.PrivateEvent.TopicName|The name of the topic in the above Azure Service Bus namespace to use for sending internal, private commands on.|Cqrs.CommandBus.Private|
|Cqrs.Azure.CommandBus.PublicEvent.TopicName|The name of the topic in the above Azure Service Bus namespace to use for sending public commands on.|Cqrs.CommandBus|
|Cqrs.Azure.CommandBus.PrivateEvent.TopicName.SubscriptionName|The name of the subscription to use to listen and retrieve internal, private commands on.||
|Cqrs.Azure.CommandBus.PublicEvent.TopicName.SubscriptionName|The name of the subscription to use to listen and retrieve public commands on.||

### Event Bus Settings
|Setting Name|Purpose|Default Value|
| ------------ | --------------- | --------------- | ----- |
|Cqrs.Azure.EventBus.ConnectionString|The connection string of the namespace in Azure to use for the sending and receiving events on.||
|Cqrs.Azure.EventBus.PrivateEvent.TopicName|The name of the topic in the above Azure Service Bus namespace to use for sending internal, private events on.|Cqrs.EventBus.Private|
|Cqrs.Azure.EventBus.PublicEvent.TopicName|The name of the topic in the above Azure Service Bus namespace to use for sending public events on.|Cqrs.EventBus|
|Cqrs.Azure.EventBus.PrivateEvent.TopicName.SubscriptionName|The name of the subscription to use to listen and retrieve internal, private events on.||
|Cqrs.Azure.EventBus.PublicEvent.TopicName.SubscriptionName|The name of the subscription to use to listen and retrieve public events on.||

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