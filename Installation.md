To install CS-CQRS, you can either:
* download the files and copy whats needed into your project,
* clone this project and reference it or 
* download the [published nuget packages](nuget-packages) from nuget.

You can currently choose to use either Greg Youngs EventStore, Azure Cosmos DB (formerly Document DB) Sql Server or MongoDB as own eventstore, or writing an adapter to use an existing eventstore should be trivial.

At this point Ninject is the IOC container of choice.