We know things have been quiet for a while - except for the continual commits - especially on our wiki. The main feedback we've been getting is an update on our roadmap and what you can expect to see in up-coming releases. So here is, at a very high level, our current roadmap:

## Version 2.0

Expected release date: 7th June 2017
* Proper akka.net support.
* Simplified SQL support for data stores and event stores.
* Updated MongoDB support for data stores and event stores.
* ASP.NET Web API support.
* Configurable ability to control soft or hard exception handling when a received command or event fails.
* MemoryCache event store for testing and short lived aggregates.
* SendAndWait commands (strongly not recommended, but highly requested none-the-less).
* Public and private event and commands buses.
* Support for multiple write connection strings to allow for data replication (e.g. write to three servers globally but read from only the one closest to you for performance and redundancy).
* Added Telemetry tracking with Azure ApplicationInsights.
* Added Azure service and event bus for event and command buses.
* Added Azure table and blob storage for data stores and event stores.
* Heaps of bugfixes.

## Version 3.0

Expected release date: TBC

* Deprecating VisualStudio UML model driven UI - VS2017 has Deprecated the UML features, so we're moving our UI. We haven't yet decided on if we'll build our own UI or if we'll integrate with something like Sparx Systems Enterprise Architect.
* Basic AWS cross platform interoperability/compatibility - our aim is that so long as you can meet our message exchange formats, messages will be able to be passed between systems built in Java or C#.

## Version 4.0

Expected release date: TBC

* .NET Core compatibility.
* Extended AWS cross platform interoperability/compatibility.