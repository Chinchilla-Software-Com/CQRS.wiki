_This is Part 3 of a four-part series describing how to build an application in .NET using the [Command-Query Responsibility Segregation](http://martinfowler.com/bliki/CQRS.html) and [Event Sourcing](http://martinfowler.com/eaaDev/EventSourcing.html) patterns, as well as the [CQRS.NET]. [Click here for Part 1](https://github.com/Chinchilla-Software-Com/CQRS/wiki/A-Beginner's-Guide-To-Implementing-CQRS-ES)._

Building from the work done in [Part 1](https://github.com/Chinchilla-Software-Com/CQRS/wiki/A-Beginner's-Guide-To-Implementing-CQRS-ES) and [Part 2](https://github.com/Chinchilla-Software-Com/CQRS/wiki/A-Beginner's-Guide-To-Implementing-CQRS-ES-Part-2:-Handling-Commands-and-Events), we are now ready to implement a front-end to our CQRS/ES system. For this demo, the front end will be a console application, and to keep things extremely simple we won't be using any container to provide Dependency Injection, instead we'll be using a sample runtime specifically for doing proof of concept projects.

# Defining and Using the Runtime
The first thing we need to do is create an instance of the sample runtime in which our CQRS/ES app will execute. That runtime will save eventstores and datastores to a SQL server. For smaller, light-weight proof of concepts you can use an in-memory eventstore. The runtime is started within the `Main()` method of the console app:

	using Cqrs.Configuration;

	static class Program
	{
		public static void Main()
		{
			using (var runtime = new SqlSampleRuntime<string, CreateMovieCommandHandler>())
			{
			}
		}
	}

With this runtime in place, we are ready to add a little logic:

	static class Program
	{
		public static void Main()
		{
			using (var runtime = new SqlSampleRuntime<string, CreateMovieCommandHandler>())
			{
				Console.WriteLine("Enter the title for a new movie.");
				string title = Console.ReadLine();
				int duration;
				do
				{
					Console.WriteLine("Enter the duration (how long) in minutes, the new movie runs for.");
					string durationValue = Console.ReadLine();
					if (int.TryParse(durationValue, out duration))
						break;
					Console.WriteLine("The entered value of {0} was not a whole number.", durationValue);
				} while (true);

				var commandPublisher = DependencyResolver.Current.Resolve<ICommandPublisher<string>>();
				commandPublisher.Publish
				(
					new CreateMovieCommand(title, DateTime.Now, duration)
				);

				Console.WriteLine("Press the any key to exit.");
				Console.ReadKey();
			}
		}
	}

This simple console application asks for the `name` and `duration` of a movie to add to the database. With the information collected from the 'user', we obtain a reference to the [command publisher](https://chinchilla-software-com.github.io/CQRS/wiki/docs/api/html/wiki/docs/api/2.2/html/Cqrs.Commands.ICommandPublisher-1.html) in-order to issue the command, this is done with the `Publish()` method. With the single call to that `Publish()` method, we're done! We have a fully-functional CQRS system!

# Order of Execution
At a high level, the order of execution when you publish a command is:

1. The `CreateMovieCommand` is placed on the `Command Bus`.
2. The `CreateMovieCommandHandler` picks up the `CreateMovieCommand` and processes it.
3. As part of the `Handle()` method, a new `Aggregate Root` is created and added to the `UnitOfWork`.
4. The `CreateMovieCommand` is passed to the `Create()` method raising a `MovieCreatedEvent`.
5. The `Commit()` method requests the `EventStore` saves the `MovieCreatedEvent`.
6. The `EventStore` first verifies the `Aggregate Root` has not been modified since it was loaded,
7. The `EventStore` then serialises the raised `MovieCreatedEvent`, saves it to the `EventStore` and then publishes it on the `EventBus`.
8. All `Event Handlers` which have subscribed (are listening for) a `MovieCreatedEvent` are delivered the event and processes it.
9. In our specific case, the `MovieCreatedEventHandler` saves the current state to the `DataStore`.

There you have it! We've got a fully-functional CQRS/ES application, with a console application front end, and a full event store. In the next and final part of this series we'll add some more events and commands, specifically ones that implement changes being made to an already-existing `Aggregate Root`, as well as list some drawbacks of this particular solution.