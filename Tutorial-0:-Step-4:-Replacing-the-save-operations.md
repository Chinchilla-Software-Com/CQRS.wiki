### Tutorial 0 Step 3
If you missed it, this is the fourth step, following on from [step 3](https://github.com/Chinchilla-Software-Com/CQRS/wiki/Tutorial-0:-Step-3:-Setting-up-the-back-end).

### To start:
Check out the code and navigate to the `/NorthwindDemo/step-3` folder.

### Sql Updates

Locate the `EventStoreTable-SqlServer.sql` sql script in the `tools` folder of `\aspnet-mvc\Northwind\tools`. Execute this script on the Northwind database to add the event store.

Next, as the CS-CQRS framework has moved on from the 1990's and integer base identifiers to using Guids/Uuids, change the primary key/index from the `OrderID` field to the `Rsn` field.