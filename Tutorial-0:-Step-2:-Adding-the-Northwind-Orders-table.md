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
* Add a new class named `Orders` in the `Orders` node/package.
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
* Add a new class named `InvoicesQueryStrategy` in the `Orders`\`Repositories`\`Queries`\`Strategies` node/package.
  * Add the `Query Strategy` stereotype from the properties dialog to class.
  * Under the `Query Strategy` stereotype:
    * Add the value `Orders` to the `AggregateRootName` property.
  * Add an operation named `WithOrderId`
    * Add the `Query Strategy Method` stereotype from the properties dialog to class.
    * Under the `Parameters` property:
      * Add the following members
        * `orderId` (Type: `Integer`)

![Query Strategy Members](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Tutorial-0/Step-2/Query-Strategy-Members.png)