### Tutorial 0 Step 3
If you missed it, this is the fourth step, following on from [step 3](https://github.com/Chinchilla-Software-Com/CQRS/wiki/Tutorial-0:-Step-3:-Setting-up-the-back-end).

### To start:
Check out the code and navigate to the `/NorthwindDemo/step-3` folder.

### Sql Updates

Locate the `EventStoreTable-SqlServer.sql` sql script in the `tools` folder of `\aspnet-mvc\Northwind\tools`. Execute this script on the Northwind database to add the event store.

Next, as the CS-CQRS framework has moved on from the 1990's and integer base identifiers to using Guids/Uuids, change the primary key/index from the `OrderID` field to the `Rsn` field.

### Hooking the WCF application into the demo

Open the `OrdersController.cs` file in the `Northwind.Web.Dashboard\Controllers\OrdersController.cs` folder. Locate the `Orders_Create` method and replace the body of the method with the following content:

			if (ModelState.IsValid)
			{
				order.OrderID = new Random(Guid.NewGuid().GetHashCode()).Next();
				var orderServiceFactory = new HttpOrderServiceChannelFactory();

				IOrderService service = orderServiceFactory.CreateChannel();
				var request2 = new ServiceRequestWithData<ISingleSignOnToken, OrderEntity>
				{
					AuthenticationToken = new SingleSignOnToken(),
					CorrelationId = Guid.NewGuid(),
					Data = new OrderEntity
					{
						OrderId = order.OrderID,
						CustomerId = order.CustomerID,
						EmployeeId = order.EmployeeID,
						OrderDate = order.OrderDate,
						ShipCountry = order.ShipCountry,
						ShipViaId = order.ShipVia,
						ShippedDate = order.ShippedDate,
						ShipName = order.ShipName,
						ShipAddress = order.ShipAddress,
						ShipCity = order.ShipCity,
						ShipPostalCode = order.ShipPostalCode
					}
				};

				// Act
				IServiceResponseWithResultData<OrderEntity> response2 = service.CreateOrder(request2);
				Guid correlationId = response2.CorrelationId;

				var request3 = new ServiceRequestWithData<ISingleSignOnToken, Guid>
				{
					AuthenticationToken = new SingleSignOnToken(),
					Data = correlationId
				};

				IEnumerable<EventData> result;
				int loopCount = 0;

				// We're using an in-process bus so this isn't actually necassary, but it demonstrates how to wait for the command and event bus to complete their processes
				do
				{
					// Wait 0.5 of a second and ask again
					if (loopCount > 0)
						System.Threading.Thread.Sleep(500);

					IServiceResponseWithResultData<IEnumerable<EventData>> response3 = service.GetEventData(request3);
					result = response3.ResultData;
					result = result.Where(x => x.EventType == typeof (OrderCreated).AssemblyQualifiedName);
				} while (!result.Any() && loopCount++ < 10);

			}
			return Json(new[] { order }.ToDataSourceResult(request, ModelState));

### Compile and Run

Once compiled, you should now be able to start up the Northwind Dashboard Application. Once running, visit the url `/Home/ProductsAndOrders` of the Northwind Dashboard Application. At the top of the orders grid is a button `Create new order`, clicking on that will activate the `new order` widget, which, when the `Update` button is clicked, the above new code will be executed, adding a new order.

### Tutorial 0 Step 5

You have now completed the fourth step of this tutorial. Your code is now ready for step 5.