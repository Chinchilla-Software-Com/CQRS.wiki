### Add a new `Module`

From the UML Explorer add a new package named `Orders` and one named `Common`. Add the `Module` stereotype from the properties dialog to both nodes/packages.

`Modules` are logical groups of entities. For a deeper understanding, review [Tutorial 3](https://github.com/Chinchilla-Software-Com/CQRS/wiki/Tutorial-3:-Defining-Business-Logic-Workflows-as-Domain-Models-::--Modules).

![Add New Module Packages](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Tutorial-0/Step-2/Add-New-Module-Packages.png)

![Set Module Stereotype To Packages](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Tutorial-0/Step-2/Set-Module-Stereotype-To-Packages.png)

### Additional Packages

Add the following additional packages to each `Module`

* Commands
* Entities
* Events
* Repositories
  * Queries
    * Strategies
* Services

### Adding an Aggregate

From the UML Explorer:
* Add a new class named `Order` in the `Orders` node/package.
  * Add the `Aggregate Root` and `Entity` stereotypes from the properties dialog to class.
  * Under the `Entity` stereotype:
    * Add the value `Orders` to the `TableName` property. This value matches up with the name of the table in the SQL database.

For each field in the `Orders` table, add a property to the new class as an `attribute`:
* OrderId (Type: `Integer`)
* CustomerId (Type: `Integer`)
* EmployeeId (Type: `Integer`)
* OrderDate (Type: `System::DateTime`)
* RequiredDate (Type: `System::DateTime`)
* ShippedDate (Type: `System::DateTime`)
* ShipViaId (Type: `Integer`)
* Freight (Type: `String`)
* ShipName (Type: `String`)
* ShipAddress (Type: `String`)
* ShipCity (Type: `String`)
* ShipRegion (Type: `String`)
* ShipPostalCode (Type: `String`)
* ShipCountry  (Type: `String`)

For each property/attribute added, add the `Aggregate Property` and `Entity Property` stereotypes.

The following properties require a custom value for the `ColumnName` property under the `Entity Property` stereotype as follows:
* OrderId (ColumnName: `OrderID`)
* CustomerId (ColumnName: `CustomerID`)
* EmployeeId (ColumnName: `EmployeeID`)
* ShipViaId (ColumnName: `ShipVia`)

![Add Order Class With Properties](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Tutorial-0/Step-2/Add-Order-Class-With-Properties.png)

### Adding a Query Strategy

From the UML Explorer:
* Add a new class named `OrderQueryStrategy` in the `Orders`\`Repositories`\`Queries`\`Strategies` node/package.
  * Add the `Query Strategy` stereotype from the properties dialog to class.
  * Under the `Query Strategy` stereotype:
    * Add the value `Orders` to the `AggregateRootName` property.
  * Add an operation named `WithOrderId`
    * Add the `Query Strategy Method` stereotype from the properties dialog to class.
    * Under the `Parameters` property:
      * Add the following members
        * `orderId` (Type: `Integer`)

![Query Strategy Members](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Tutorial-0/Step-2/Query-Strategy-Members.png)

### Generate
Right click on the root level node in the UML Model Explorer and select "Generate Code". This will automatically generate all the code necessary for you. No need to mash a keyboard to code things that should be done for you. Here is where you will see how using this platform will save you hours of work.

![Set Up Code Generation](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Tutorial-0/Set-Up-Code-Generation.png)

### Generated Artefacts

Of note the following items are some of the more important items generated for you:
* Commands
  * CreateOrder
  * UpdateOrder
  * DeleteOrder
* Events
  * OrderCreated
  * OrderUpdated
  * OrderDeleted
* Aggregates
  * Order
* Entities
  * OrderEntity
* Command Handlers
  * CreateOrderCommandHandler
  * UpdateOrderCommandHandler
  * DeleteOrderCommandHandler
* Event Handlers
  * OrderCreatedEventHandler
  * OrderUpdatedEventHandler
  * OrderDeletedEventHandler
* Repositories
  * OrderRepository
* Query Strategies
  * OrderQueryStrategy
  * OrderQueryStrategyBuilder

### Manual Coding

Everything at this point should compile, but a small amount of code is required to resolve run-time issues.

In the `\aspnet-mvc\Northwind.Domain\Northwind\Domain\Orders\Repositories\Queries\Strategies` folder located and open the `OrderQueryStrategyBuilder.cs` file. This file is a generated stub for you, it will not be over-written so you can safely code here, and in fact that's exactly what we need to do.

Remove the `throw new NotImplementedException();` code from the `GeneratePredicateWithOrderId` stub method and add the following block of code.

			var orderId = parameters.GetValue<int>(0);

			var query = (resultingQueryable ?? leftHandQueryable ?? GetEmptyQueryPredicate());

			resultingQueryable = query.Where
			(
				order => order.OrderId == orderId
			);

and then add the following method to the bottom of the file


		#region Overrides of QueryBuilder<OrderEntityQueryStrategy,Entities.OrderEntity>

		protected override IQueryable<Entities.OrderEntity> GetEmptyQueryPredicate()
		{
			return DataStore;
		}

		#endregion

### At this point the code should now compile and is just about ready to run.