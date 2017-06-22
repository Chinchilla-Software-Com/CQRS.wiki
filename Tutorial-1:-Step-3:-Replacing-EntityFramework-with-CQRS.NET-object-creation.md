## Tutorial 1 Step 2
If you missed it, this is the second step, following on from [step 2](https://github.com/Chinchilla-Software-Com/CQRS/wiki/Tutorial-1:-Step-2:-Replacing-EntityFramework-with-CQRS.NET-queries).

## Add CQRS.NET Aggregates, commands, events and handlers

1. Change the following app setting:
`			<add key="EditingEnabled" value="true" />`

2. Add a new class for `OrderCreated` as follows:

`	// C#`

	namespace KendoUI.Northwind.Dashboard.Code.Events
	{
		using System;
		using System.Collections.Generic;
		using System.Runtime.Serialization;
		using Cqrs.Events;

		public class OrderCreated : IEvent<string>
		{
			#region Implementation of IEvent

			[DataMember]
			public Guid Id
			{
				get
				{
					return Rsn;
				}
				set
				{
					Rsn = value;
				}
			}

			[DataMember]
			public int Version { get; set; }

			[DataMember]
			public DateTimeOffset TimeStamp { get; set; }

			#endregion

			#region Implementation of IMessageWithAuthenticationToken<string>

			public string AuthenticationToken { get; set; }

			#endregion

			#region Implementation of IMessage

			public Guid CorrelationId { get; set; }

			/// <summary>
			/// The originating framework this message was sent from.
			/// </summary>
			public string OriginatingFramework { get; set; }

			/// <summary>
			/// The frameworks this <see cref="T:Cqrs.Messages.IMessage"/> has been delivered to/sent via already.
			/// </summary>
			public IEnumerable<string> Frameworks { get; set; }

			#endregion

			[DataMember]
			public Guid Rsn { get; set; }

			[DataMember]
			public int OrderId { get; private set; }

			[DataMember]
			public string CustomerId { get; private set; }

			[DataMember]
			public int? EmployeeId { get; private set; }

			[DataMember]
			public DateTime? OrderDate { get; private set; }

			[DataMember]
			public DateTime? RequiredDate { get; private set; }

			[DataMember]
			public DateTime? ShippedDate { get; private set; }

			[DataMember]
			public int? ShipViaId { get; private set; }

			[DataMember]
			public decimal? Freight { get; private set; }

			[DataMember]
			public string ShipName { get; private set; }

			[DataMember]
			public string ShipAddress { get; private set; }

			[DataMember]
			public string ShipCity { get; private set; }

			[DataMember]
			public string ShipRegion { get; private set; }

			[DataMember]
			public string ShipPostalCode { get; private set; }

			[DataMember]
			public string ShipCountry { get; private set; }


			public OrderCreated(Guid rsn, int orderId, string customerId, int? employeeId, DateTime? orderDate, DateTime? requiredDate, DateTime? shippedDate, int? shipViaId, decimal? freight, string shipName, string shipAddress, string shipCity, string shipRegion, string shipPostalCode, string shipCountry)
			{
				Rsn = rsn;
				OrderId = orderId;
				CustomerId = customerId;
				EmployeeId = employeeId;
				OrderDate = orderDate;
				RequiredDate = requiredDate;
				ShippedDate = shippedDate;
				ShipViaId = shipViaId;
				Freight = freight;
				ShipName = shipName;
				ShipAddress = shipAddress;
				ShipCity = shipCity;
				ShipRegion = shipRegion;
				ShipPostalCode = shipPostalCode;
				ShipCountry = shipCountry;
			}
		}
	}

3. Add a new class for the `Order` aggregate root as follows:

`	// C#`

	namespace KendoUI.Northwind.Dashboard.Code
	{
		using System;
		using cdmdotnet.Logging;
		using Cqrs.Configuration;
		using Cqrs.Domain;
		using Events;

		public class Order : AggregateRoot<string>
		{
			protected Guid Rsn
			{
				get { return Id; }
				private set { Id = value; }
			}

			protected IDependencyResolver DependencyResolver { get; private set; }

			protected ILogger Logger { get; private set; }

			/// <summary>
			/// A constructor for the <see cref="Cqrs.Domain.Factories.IAggregateFactory"/>.
			/// </summary>
			private Order()
			{
			}

			/// <summary>
			/// A constructor for the <see cref="Cqrs.Domain.Factories.IAggregateFactory"/> to operate with new instances.
			/// </summary>
			private Order(IDependencyResolver dependencyResolver, ILogger logger)
				: this()
			{
				DependencyResolver = dependencyResolver;
				Logger = logger;
			}

			/// <summary>
			/// A constructor for the <see cref="Cqrs.Domain.Factories.IAggregateFactory"/> to operate with existing instances.
			/// </summary>
			public Order(IDependencyResolver dependencyResolver, ILogger logger, Guid rsn)
				: this (dependencyResolver, logger)
			{
				Rsn = rsn;
			}
	}

4. Add a `Create` method to the newly created `Order` class as follows:

`	// C#`

			/// <summary>
			/// Create a new Order
			/// </summary>
			public virtual void CreateOrder(int orderId, string customerId, int? employeeId, DateTime? orderDate, DateTime? requiredDate, DateTime? shippedDate, int? shipViaId, decimal? freight, string shipName, string shipAddress, string shipCity, string shipRegion, string shipPostalCode, string shipCountry)
			{
				ApplyChange(new OrderCreated(Rsn, orderId, customerId, employeeId, orderDate, requiredDate, shippedDate, shipViaId, freight, shipName, shipAddress, shipCity, shipRegion, shipPostalCode, shipCountry));
			}
		}

5. Add a new class `CreateOrderCommand` as follows:

`	// C#`

	namespace KendoUI.Northwind.Dashboard.Code.Commands
	{
		using System;
		using System.Collections.Generic;
		using System.Runtime.Serialization;
		using Cqrs.Commands;
		using Cqrs.Entities;
		using Models;

		/// <summary>
		/// A <see cref="ICommand{TAuthenticationToken}"/> that requests a new order gets created.
		/// </summary>
		public class CreateOrderCommand : ICommand<string>
		{
			#region Implementation of ICommand

			[DataMember]
			public Guid Id
			{
				get { return Rsn; }
				set { Rsn = value; }
			}

			[DataMember]
			public int ExpectedVersion { get; set; }

			#endregion

			#region Implementation of IMessageWithAuthenticationToken<string>

			[DataMember]
			public string AuthenticationToken { get; set; }

			#endregion

			#region Implementation of IMessage

			[DataMember]
			public Guid CorrelationId { get; set; }

			/// <summary>
			/// The originating framework this message was sent from.
			/// </summary>
			public string OriginatingFramework { get; set; }

			/// <summary>
			/// The frameworks this <see cref="T:Cqrs.Messages.IMessage"/> has been delivered to/sent via already.
			/// </summary>
			public IEnumerable<string> Frameworks { get; set; }

			#endregion

			[DataMember]
			public Guid Rsn { get; set; }

			[DataMember]
			public int OrderId { get; private set; }

			[DataMember]
			public string CustomerId { get; private set; }

			[DataMember]
			public int? EmployeeId { get; private set; }

			[DataMember]
			public DateTime? OrderDate { get; private set; }

			[DataMember]
			public DateTime? RequiredDate { get; private set; }

			[DataMember]
			public DateTime? ShippedDate { get; private set; }

			[DataMember]
			public int? ShipViaId { get; private set; }

			[DataMember]
			public decimal? Freight { get; private set; }

			[DataMember]
			public string ShipName { get; private set; }

			[DataMember]
			public string ShipAddress { get; private set; }

			[DataMember]
			public string ShipCity { get; private set; }

			[DataMember]
			public string ShipRegion { get; private set; }

			[DataMember]
			public string ShipPostalCode { get; private set; }

			[DataMember]
			public string ShipCountry { get; private set; }

			public CreateOrderCommand(Guid rsn, int orderId, string customerId, int? employeeId, DateTime? orderDate, DateTime? requiredDate, DateTime? shippedDate, int? shipViaId, decimal? freight, string shipName, string shipAddress, string shipCity, string shipRegion, string shipPostalCode, string shipCountry)
			{
				Rsn = rsn;
				OrderId = orderId;
				CustomerId = customerId;
				EmployeeId = employeeId;
				OrderDate = orderDate;
				RequiredDate = requiredDate;
				ShippedDate = shippedDate;
				ShipViaId = shipViaId;
				Freight = freight;
				ShipName = shipName;
				ShipAddress = shipAddress;
				ShipCity = shipCity;
				ShipRegion = shipRegion;
				ShipPostalCode = shipPostalCode;
				ShipCountry = shipCountry;
			}

			/// <summary>
			/// Explicit cast of <see cref="OrderViewModel"/> to <see cref="CreateOrderCommand"/>
			/// </summary>
			/// <param name="order">A <see cref="OrderViewModel"/> <see cref="Entity"/> to convert</param>
			/// <returns>A <see cref="CreateOrderCommand"/> object</returns>
			public static explicit operator CreateOrderCommand(OrderViewModel order)
			{
				var result = new CreateOrderCommand
				(
					Guid.NewGuid(),
					order.OrderID,
					order.CustomerID,
					order.EmployeeID,
					order.OrderDate,
					null,
					order.ShippedDate,
					order.ShipVia,
					order.Freight,
					order.ShipName,
					order.ShipAddress,
					order.ShipCity,
					null,
					order.ShipPostalCode,
					order.ShipCountry
				);

				return result;
			}
		}
	}


6. Add a new class `CreateOrderCommandHandler` as follows:

`	// C#`

	namespace KendoUI.Northwind.Dashboard.Code.Commands.Handlers
	{
		using Cqrs.Domain;
		using System;
		using Cqrs.Commands;
		using Cqrs.Configuration;
		using cdmdotnet.Logging;

		/// <summary>
		/// Responds to any <see cref="CreateOrderCommand"/>, creates new <see cref="Order"/> instance and passes the contents of the <see cref="CreateOrderCommand"/> to it.
		/// </summary>
		public class CreateOrderCommandHandler : ICommandHandler<string, CreateOrderCommand>
		{
			protected IUnitOfWork<string> UnitOfWork { get; private set; }

			protected IDependencyResolver DependencyResolver { get; private set; }

			protected ILogger Logger { get; private set; }

			public CreateOrderCommandHandler(IUnitOfWork<string> unitOfWork, IDependencyResolver dependencyResolver, ILogger logger)
			{
				UnitOfWork = unitOfWork;
				DependencyResolver = dependencyResolver;
				Logger = logger;
			}

			#region Implementation of ICommandHandler<in CreateOrder>

			public void Handle(CreateOrderCommand command)
			{
				// As this is a request to create an order, create a new order and add it to the UnitOfWork
				Order item = new Order(DependencyResolver, Logger, command.Rsn == Guid.Empty ? Guid.NewGuid() : command.Rsn);
				UnitOfWork.Add(item);
				// Request the Order be created
				item.CreateOrder(command.OrderId, command.CustomerId, command.EmployeeId, command.OrderDate, command.RequiredDate, command.ShippedDate, command.ShipViaId, command.Freight, command.ShipName, command.ShipAddress, command.ShipCity, command.ShipRegion, command.ShipPostalCode, command.ShipCountry);
				// Commit your changes and publish any events
				UnitOfWork.Commit();
			}

			#endregion
		}
	}

7. Add a new class `OrderCreatedEventHandler` as follows:

`	// C#`

	namespace KendoUI.Northwind.Dashboard.Code.Events.Handlers
	{
		using cdmdotnet.AutoMapper;
		using Cqrs.Events;
		using Entities;
		using Repositories;

		public class OrderCreatedEventHandler : IEventHandler<string, OrderCreated>
		{
			protected IAutomapHelper AutomapHelper { get; private set; }

			protected IOrderRepository OrderRepository { get; private set; }

			public OrderCreatedEventHandler(IAutomapHelper automapHelper, IOrderRepository repository)
			{
				AutomapHelper = automapHelper;
				OrderRepository = repository;
			}

			#region Implementation of IEventHandler<in OrderCreated>

			public void Handle(OrderCreated @event)
			{
				// As the entities match very closely, use the auto-mapper to save writing code.
				OrderEntity entity = AutomapHelper.Automap<OrderCreated, OrderEntity>(@event);

				// As this is the creation of a new order, pass the entity to the Repository for creation and persisted
				OrderRepository.Create(entity);
			}

			#endregion
		}
	}

8. Add the follow packages:
* `Cqrs.Ninject.InProcess.CommandBus`
* `Cqrs.Ninject.InProcess.EventBus`
* `Cqrs.Web.Mvc`

9. Modify the `ConfigureNinject` method in the `NorthwindConfiguration` class you create in step 2.14 as follows:

`	// C#`

		public static void ConfigureNinject()
		{
			NinjectDependencyResolver.ModulesToLoad.Add(new NorthwindModule());
			NinjectDependencyResolver.ModulesToLoad.Add(new InProcessCommandBusModule<string>());
			NinjectDependencyResolver.ModulesToLoad.Add(new InProcessEventBusModule<string>());
			NinjectDependencyResolver.ModulesToLoad.Add(new SimplifiedSqlModule<string>());
		}

10. Add the following app setting:

`		<add key="Cqrs.SqlEventStore.ConnectionStringName" value="CQRSNorthwindEventStore" />`

11. Add the following connection string (adjusting as necessary):

`		<add name="CQRSNorthwindEventStore" connectionString="Data Source=(LocalDb)\MSSQLLocalDB;AttachDbFilename=|DataDirectory|\NORTHWND.MDF;Integrated Security=SSPI;MultipleActiveResultSets=True;Connect Timeout=30;Application Name=CQRS EventStore;User Instance=True" providerName="System.Data.SqlClient" />`

12. Add the following namespaces to `OrdersController` class
* `using Cqrs.Commands;`
* `using Cqrs.Web.Mvc;`
* `using KendoUI.Northwind.Dashboard.Code.Commands;`
* `using KendoUI.Northwind.Dashboard.Code.Events;`

13. Modify the `constructor` method in the `OrdersController ` class as follows:

`	// C#`

		protected IPublishAndWaitCommandPublisher<string> CommandPublisher { get; private set; }

		public OrdersController(IOrderRepository orderRepository, IQueryFactory queryFactory, IPublishAndWaitCommandPublisher<string> commandPublisher)
		{
			OrderRepository = orderRepository;
			QueryFactory = queryFactory;
			CommandPublisher = commandPublisher;
		}

14. Modify the `Orders_Create` method in the `OrdersController ` class as follows:

`	// C#`

		public ActionResult Orders_Create([DataSourceRequest]DataSourceRequest request, [ModelBinder(typeof(NullableGuidBinder))]OrderViewModel order)
		{
			if (ModelState.IsValid)
			{
				// Cast the view model into a create command, and publish the command, waiting for an OrderCreated event
				// The Telerik Northwind dashboard website is synchronous not asynchronous.
				var command = (CreateOrderCommand) order;
				OrderCreated orderCreatedEvent = CommandPublisher.PublishAndWait<CreateOrderCommand, OrderCreated>(command);
				// Refresh server defined values from data store.
				OrderViewModel newOrder = GetOrders(orderCreatedEvent.Rsn).Single();
				order.OrderID = newOrder.OrderID;
				order.Rsn = newOrder.Rsn;
			}
			return Json(new[] { order }.ToDataSourceResult(request, ModelState));
		}

15. Add the following namespaces to `Global.asax.cs`
* `using Cqrs.Configuration;`
* `using KendoUI.Northwind.Dashboard.Code;`

16. Add the following to `Global.asax.cs`

`	// C#`

		protected override BusRegistrar RegisterCommandAndEventHandlers()
		{
			BusRegistrar registrar = base.RegisterCommandAndEventHandlers();
			registrar.Register(typeof(Order));
			return registrar;
		}

17. CQRS.NET add an automated audit log (otherwise known as event store) ensuring all operations are audited and recorded. Execute the SQL script `\tools\EventStoreTable-SqlServer.sql`.
* If using SqlExpress or LocalDB you might need to remove the following `SET` operations at the beginning of the file

`	-- SQL`

	SET ANSI_NULLS ON
	GO

	SET QUOTED_IDENTIFIER ON
	GO
* If using SqlExpress or LocalDB you might need to remove the following `CREATE PARTITION` operations

`	-- SQL`

	CREATE PARTITION FUNCTION PF_EventStore_AggregateRsn (uniqueidentifier)
	AS RANGE RIGHT
	FOR VALUES
	(
	   N'00000000-0000-0000-0000-0D0000000000', 
	   N'00000000-0000-0000-0000-1A0000000000', 
	   N'00000000-0000-0000-0000-270000000000', 
	   N'00000000-0000-0000-0000-340000000000', 
	   N'00000000-0000-0000-0000-410000000000', 
	   N'00000000-0000-0000-0000-4E0000000000', 
	   N'00000000-0000-0000-0000-5B0000000000', 
	   N'00000000-0000-0000-0000-680000000000', 
	   N'00000000-0000-0000-0000-750000000000', 
	   N'00000000-0000-0000-0000-820000000000', 
	   N'00000000-0000-0000-0000-8F0000000000', 
	   N'00000000-0000-0000-0000-9C0000000000', 
	   N'00000000-0000-0000-0000-A90000000000', 
	   N'00000000-0000-0000-0000-B60000000000', 
	   N'00000000-0000-0000-0000-C30000000000', 
	   N'00000000-0000-0000-0000-D00000000000', 
	   N'00000000-0000-0000-0000-DD0000000000', 
	   N'00000000-0000-0000-0000-EA0000000000', 
	   N'00000000-0000-0000-0000-F70000000000' 
	) ;
	GO

	CREATE PARTITION SCHEME PS_EventStore_AggregateRsn
	AS PARTITION PF_EventStore_AggregateRsn ALL TO ([PRIMARY]) 
	GO

* If using SqlExpress or LocalDB and you needed to remove the `CREATE PARTITION` operations, you'll also need to update the `CREATE CLUSTERED INDEX [IX_AggregateRsn]` operations as follow:

`	-- SQL`

	CREATE CLUSTERED INDEX [IX_AggregateRsn] ON [dbo].[EventStore]
	(
		[AggregateRsn] ASC
	)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, SORT_IN_TEMPDB = OFF, DROP_EXISTING = OFF, ONLINE = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON)
	-- ON PS_EventStore_AggregateRsn(AggregateRsn)
	GO

18. Compile and run the site.
19. Navigate to `PRODUCTS & ORDERS`
20. Click the `Create new Order` button that is now visible at the top of the grid.
21. Add a new `Order`. Congratulations you now have a new `Order` added to the database.

## Tutorial 1 Step 4

You have now replaced the EntityFramework create (database row insert) operations with CQRS.NET on an existing website without changing your existing DB in a way that would break any existing code. Your code is now ready for [step 4](https://github.com/Chinchilla-Software-Com/CQRS/wiki/Tutorial-1:-Step-4:-Replacing-EntityFramework-with-CQRS.NET-object-updates), where we will replace object update (database row update) operations that use EntityFramework with CQRS.NET.