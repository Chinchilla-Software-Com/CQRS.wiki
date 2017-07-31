Nightly build packages and symbols available at https://cqrs-nightly-nuget-builds.azurewebsites.net/

Here is a list of the nuget packages and a brief description of each package.

### Core
* [Cqrs](https://www.nuget.org/packages/Cqrs) - The core library that includes everything needed for a quick and simple CQRS system using SQL server.

### APIs

* [Cqrs.WebApi](https://www.nuget.org/packages/Cqrs.WebApi) - Adds support for [ASP.NET Web API](https://www.asp.net/web-api) as well as [SignalR](https://www.asp.net/signalr) websocket communication.
* [Cqrs.Web.Mvc](https://www.nuget.org/packages/Cqrs.Web.Mvc) - Adds support for [ASP.NET MVC](https://www.asp.net/mvc)

### Persistence
#### MondoDB
* [Cqrs.Mongo](https://www.nuget.org/packages/Cqrs.Mongo) - Legacy [MongoDB 2.x](https://www.mongodb.com/) for CQRS.NET on .net 4.0. This includes [MongoDB](https://www.mongodb.com/) requirements for persisting entities, views and projections.
* [Cqrs.MongoDB](https://www.nuget.org/packages/Cqrs.MongoDB) - [MongoDB 3.x](https://www.mongodb.com/) for CQRS.NET on .net 4.5. This includes [MongoDB](https://www.mongodb.com/) requirements for persisting events, entities, views, projections and event sourcing.
#### SQL
* [Cqrs.Sql](https://www.nuget.org/packages/Cqrs.Sql) - This includes [Entity Framework](https://msdn.microsoft.com/en-us/library/aa937723(v=vs.113).aspx) requirements for persisting entities, views and projections with complex models and data structures that exceed the [Linq2SQL](https://msdn.microsoft.com/en-us/library/bb425822.aspx) support provided in the base CQRS.NET library.
#### Azure
* [Cqrs.Azure.DocumentDb](https://www.nuget.org/packages/Cqrs.Azure.DocumentDb) - Includes [Azure Cosmos DB (formerly DocumentDB)](https://azure.microsoft.com/en-us/services/cosmos-db/) requirements for persisting events, entities, views and projections and event sourcing.
* [Cqrs.Azure.BlobStorage](https://www.nuget.org/packages/Cqrs.Azure.BlobStorage) - Includes [Azure Blob Storage](https://azure.microsoft.com/en-us/services/storage/blobs/) (version 7.2.1 for CQRS.NET on .net 4.0) requirements for persisting events, entities, views and projections and event sourcing using 
* [Cqrs.Azure.Storage](https://www.nuget.org/packages/Cqrs.Azure.Storage) - Includes [Azure Blob Storage](https://azure.microsoft.com/en-us/services/storage/blobs/) (version 8.0 for CQRS.NET on .net 4.5) requirements for persisting events, entities, views and projections and event sourcing.
#### Other
* [Cqrs.EventStore](https://www.nuget.org/packages/Cqrs.EventStore) - Includes [Greg Young's EventStore](https://geteventstore.com/) requirements for persisting events and event sourcing.

### Configuration
* [Cqrs.Azure.ConfigurationManager](https://www.nuget.org/packages/Cqrs.Azure.ConfigurationManager) - Includes [Azure ConfigurationManager](https://www.nuget.org/packages/Microsoft.WindowsAzure.ConfigurationManager) requirements for setting configuration via cloud service files or in the Azure Portal.

### Networking
#### Azure
* [Cqrs.Azure.ServiceBus](https://www.nuget.org/packages/Cqrs.Azure.ServiceBus) - Includes [Azure ServiceBus](https://azure.microsoft.com/en-us/services/service-bus/) requirements for using the Azure ServiceBus as a command and event bus.
* [Cqrs.Azure.ServiceBusHub](https://www.nuget.org/packages/Cqrs.Azure.ServiceBusHub) - Includes [Azure Event Hub](https://azure.microsoft.com/en-us/services/event-hubs/) requirements for using the Azure Event Hubs as a command and event bus.
#### Other
* [Cqrs.Akka](https://www.nuget.org/packages/Cqrs.Akka) - Includes [Akka.net](https://getakka.net/) requirements for using the Akka.Net as a command and event bus  as well as concurrency control.

### Dependency Injection / Inversion Of Control
#### Ninject
* [Cqrs.Ninject](https://www.nuget.org/packages/Cqrs.Ninject) - Includes [Ninject](http://www.ninject.org/) configuration to use Simplified SQL queries or an InMemoryCache based event store. This event store is great when you're doing data transformations or data importing/exporting/migrations. You can configure how long events will stay in the event store before being flushed controlling how much memory is in use.
* [Cqrs.Ninject.InProcess.CommandBus](https://www.nuget.org/packages/Cqrs.Ninject.InProcess.CommandBus) - Includes [Ninject](http://www.ninject.org/) configuration for the using an in-process for command bus. Great if you are starting out and don't yet need to scale to multiple machines/servers/instances but what to start with a solid architecture.
* [Cqrs.Ninject.InProcess.EventBus](https://www.nuget.org/packages/Cqrs.Ninject.InProcess.EventBus) - Includes [Ninject](http://www.ninject.org/) configuration for the using an in-process for event bus. Great if you are starting out and don't yet need to scale to multiple machines/servers/instances but what to start with a solid architecture.
* [Cqrs.Ninject.InProcess.EventStore](https://www.nuget.org/packages/Cqrs.Ninject.InProcess.EventStore) - Includes [Ninject](http://www.ninject.org/) configuration for the using an in-process for event store... Surprise... it doesn't persist and unlike the InMemoryCache event store it doesn't flush any data within it which means it will continue to consume memory until the program or website is restarted (or runs out of memory), so it's probably only good for unit and integration tests.

* [Cqrs.Ninject.Mongo](https://www.nuget.org/packages/Cqrs.Ninject.Mongo) - Includes [Ninject](http://www.ninject.org/) configuration for the [Cqrs.Mongo](https://www.nuget.org/packages/Cqrs.Mongo) package.
* [Cqrs.Ninject.MongoDB](https://www.nuget.org/packages/Cqrs.Ninject.MongoDB) - Includes [Ninject](http://www.ninject.org/) configuration for the [Cqrs.Mongo](https://www.nuget.org/packages/Cqrs.MongoDB) package.
* [Cqrs.Ninject.MongoDB](https://www.nuget.org/packages/Cqrs.Ninject.MongoDB) - Includes [Ninject](http://www.ninject.org/) configuration for the [Cqrs.Mongo](https://www.nuget.org/packages/Cqrs.MongoDB) package.
* [Cqrs.Ninject.Azure.DocumentDb](https://www.nuget.org/packages/Cqrs.Ninject.MongoDB) - Includes [Ninject](http://www.ninject.org/) configuration for the [Cqrs.Azure.DocumentDb](https://www.nuget.org/packages/Cqrs.Azure.DocumentDb) package.
* [Cqrs.Ninject.Azure.BlobStorage](https://www.nuget.org/packages/Cqrs.Ninject.Azure.BlobStorage) - Includes [Ninject](http://www.ninject.org/) configuration for the [Cqrs.Mongo](https://www.nuget.org/packages/Cqrs.Azure.BlobStorage) package.
* [Cqrs.Ninject.EventStore](https://www.nuget.org/packages/Cqrs.Ninject.EventStore) - Includes [Ninject](http://www.ninject.org/) configuration for the [Cqrs.Mongo](https://www.nuget.org/packages/Cqrs.EventStore) package.

* [Cqrs.Ninject.Azure.ServiceBus.CommandBus](https://www.nuget.org/packages/Cqrs.Ninject.Azure.ServiceBus.CommandBus) - Includes [Ninject](http://www.ninject.org/) configuration to use the [Cqrs.ServiceBus](https://www.nuget.org/packages/Cqrs.ServiceBus) package as a command bus only.
* [Cqrs.Ninject.Azure.ServiceBus.EventBus](https://www.nuget.org/packages/Cqrs.Ninject.Azure.ServiceBus.EventBus) - Includes [Ninject](http://www.ninject.org/) configuration to use the [Cqrs.ServiceBus](https://www.nuget.org/packages/Cqrs.ServiceBus) package as a event bus only.

* [Cqrs.Ninject.Azure.EventHub.CommandBus](https://www.nuget.org/packages/Cqrs.Ninject.Azure.EventHub.CommandBus) - Includes [Ninject](http://www.ninject.org/) configuration to use the [Cqrs.ServiceBusHub](https://www.nuget.org/packages/Cqrs.ServiceBusHub) package as a command bus only.
* [Cqrs.Ninject.Azure.EventHub.EventBus](https://www.nuget.org/packages/Cqrs.Ninject.Azure.EventHub.EventBus) - Includes [Ninject](http://www.ninject.org/) configuration to use the [Cqrs.ServiceBusHub](https://www.nuget.org/packages/Cqrs.ServiceBusHub) package as a event bus only.

* [Cqrs.Ninject.Akka](https://www.nuget.org/packages/Cqrs.Ninject.Akka) - Includes [Ninject](http://www.ninject.org/) configuration for the [Cqrs.Akka](https://www.nuget.org/packages/Cqrs.Akka) package.

### Advanced Visual Modelling

* Cqrs.Modelling.UmlProfiles - Includes T4 templates and a VISX extension so you can use the built-in UML modelling. features of Visual Studio 2012 or above... Sort of works for Visual Studio 2010, but not really.