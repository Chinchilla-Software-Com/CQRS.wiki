Here is a list of the nuget packages and a brief description of each package.

* [Cqrs](https://www.nuget.org/packages/Cqrs)
* [Cqrs.Mongo](https://www.nuget.org/packages/Cqrs.Mongo) - Includes MongoDB requirements for persisting entities, views and projections.
* [Cqrs.EventStore](https://www.nuget.org/packages/Cqrs.EventStore) - Includes Greg Youngs EventStore requirements for persisting events.
* [Cqrs.Azure.ServiceBus](https://www.nuget.org/packages/Cqrs.Azure.ServiceBus) - Includes Azure Service requirements for using the Azure ServiceBus as a command and event bus.
* [Cqrs.Azure.DocumentDb](https://www.nuget.org/packages/Cqrs.Azure.DocumentDb) - Includes Azure DocumentDB requirements for persisting events, entities, views and projections.
* [Cqrs.Azure.ConfigurationManager](https://www.nuget.org/packages/Cqrs.Azure.ConfigurationManager) - Includes Azure ConfigurationManager requirements for setting configuration via cloud service files etc. Read up on the nuget package [Microsoft.WindowsAzure.ConfigurationManager](https://www.nuget.org/packages/Microsoft.WindowsAzure.ConfigurationManager).
* [Cqrs.Ninject.Mongo](https://www.nuget.org/packages/Cqrs.Ninject.Mongo) - Includes Ninject configuration for the Cqrs.Mongo package.
* [Cqrs.Ninject.EventStore](https://www.nuget.org/packages/Cqrs.Ninject.EventStore) - Includes Ninject configuration for the Cqrs.EventStore package.
* [Cqrs.Ninject.Azure.ServiceBus.CommandBus](https://www.nuget.org/packages/Cqrs.Ninject.Azure.ServiceBus.CommandBus) - Includes Ninject configuration for the Cqrs.Azure.ServiceBus package for command bus'ing only.
* [Cqrs.Ninject.Azure.ServiceBus.EventBus](https://www.nuget.org/packages/Cqrs.Ninject.Azure.ServiceBus.EventBus) - Includes Ninject configuration for the Cqrs.Azure.ServiceBus package for event bus'ing only
* [Cqrs.Ninject.Azure.DocumentDb](https://www.nuget.org/packages/Cqrs.Ninject.Azure.DocumentDb) - Includes Ninject configuration for the Cqrs.Azure.DocumentDb package.
* [Cqrs.Ninject.InProcess.CommandBus](https://www.nuget.org/packages/Cqrs.Ninject.InProcess.CommandBus) - Includes Ninject configuration for the using an in-process for command bus.
* [Cqrs.Ninject.InProcess.EventBus](https://www.nuget.org/packages/Cqrs.Ninject.InProcess.EventBus) - Includes Ninject configuration for the using an in-process for event bus.
* [Cqrs.Ninject.InProcess.EventStore](https://www.nuget.org/packages/Cqrs.Ninject.InProcess.EventStore) - Includes Ninject configuration for the using an in-process for event store... Surprise... it doesn't persist, so it's probably only good for unit and integration tests.
* Cqrs.Modelling.UmlProfiles - Includes T4 templates and a VISX extension so you can use the built-in UML modelling. features of Visual Studio 2012 or above... Sort of works for Visual Studio 2010, but not really.