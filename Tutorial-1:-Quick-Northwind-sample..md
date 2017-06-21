## Download the Northwind Dashboard

Download the Telerik Northwind Dashboard from (https://github.com/telerik/kendoui-northwind-dashboard)

Upgrade to .net 4.5
Upgrade Newtonsoft.Json
close and re-open the solution to update MVC / WebAPI
Step 2 - no
Step 3 - with <string>
Step 4 - different
Step 5 ???
Step 7 - no
Step 8 - no
new Step
Add Startup Class with 
	[assembly: Microsoft.Owin.OwinStartup(typeof(KendoUI.Northwind.Dashboard.Startup))]

	namespace KendoUI.Northwind.Dashboard
	{
		using Owin;

		public partial class Startup
		{
			public void Configuration(IAppBuilder app)
			{
			}
		}
	}

Add System.Data.Linq assembly
Add Order entity class
Add IDomainDataStoreFactory
Add DomainDataStoreFactory
Add IOrderRepository
Add OrderRepository
Add OrderQueryStrategy

Add to global.asax.cs

		protected override void Application_BeginRequest(object sender, EventArgs e)
		{
			try
			{
				ICorrelationIdHelper correlationIdHelper = NinjectDependencyResolver.Current.Resolve<ICorrelationIdHelper>();
				correlationIdHelper.SetCorrelationId(Guid.NewGuid());
			}
			catch (NullReferenceException) { }
		}

Step 4.4
- NorthwindModule
- NorthwindConfiguration
Add appsetting and connection string for SQL data store
Run Sql to update Northwind
Update OrderController




NOW CREATE

change app setting
			<add key="EditingEnabled" value="true" />
Add created order event
Add order aggregate
	- Add create method
Add create order command
Add create order command handler
Add created order event handlers
Step 4.1, 4.2 and 4.3
Modify existing 4.4
Update OrdersController > Orders_Create
Update global.asax.cs
		protected override BusRegistrar RegisterCommandAndEventHandlers()
		{
			BusRegistrar registrar = base.RegisterCommandAndEventHandlers();
			registrar.Register(typeof(Order));
			return registrar;
		}

NOW UPDATE

Add updated order event
Update order aggregate
	- Add update method
Add update order command
Add update order command handler
Add updated order event handlers

NOW DELETE

Add deleted order event
Update order aggregate
	- Add delete method
Add delete order command
Add delete order command handler
Add deleted order event handlers
