### Tutorial 0 Step 2
If you missed it, this is the third step, following on from [step 2](https://github.com/Chinchilla-Software-Com/CQRS/wiki/Tutorial-0:-Step-2:-Adding-the-Northwind-Orders-table).

### To start:
Check out the code and navigate to the `/NorthwindDemo/step-2` folder.

### The plan
This tutorial will demonstrate how to have a separated back-end. This will be in the form of a separate website that is communicated with via WCF. This simulates how you can use a cloud provider like [Microsoft Azure](https://azure.microsoft.com/en-us/) and [Azure websites/app](https://azure.microsoft.com/en-us/services/app-service/web/) to scale up your back-end as required. The rest of this tutorial will not go into how you scale [Azure websites/app](https://azure.microsoft.com/en-us/services/app-service/web/), there is much better advise available using Google to research that topic.

### Prepare new `Host` projects
To prepare your solution for WCF we need to create some new projects. These project will be collectively called the `host` system. To start, create the following new project:
*  `Northwind.Domain.Host` (Type: `class library`)
  * References:
    * Northwind
    * Northwind.Domain
    * Northwind.Domain.Ninject
    * System.Configuration
    * System.Runtime.Serialization
    * System.ServiceModel
  * NuGet Packages:
    * Cqrs
    * Cqrs.Ninject
    * Cqrs.Ninject.InProcess.CommandBus
    * Cqrs.Ninject.InProcess.EventBus

Add a folder named `Configuration`, and then add a class in the new folder named `ServicePointManagerConfiguration.cs` adding the following content.

	using System.Net;

	public class ServicePointManagerConfiguration
	{
		public void Start()
		{
			// https://alexandrebrisebois.wordpress.com/2013/03/24/why-are-webrequests-throttled-i-want-more-throughput/
			ServicePointManager.UseNagleAlgorithm = false;
			ServicePointManager.DefaultConnectionLimit = 1000;
		}
	}

Add another class named `DomainConfiguration.cs` adding the following content.

	using Cqrs.Authentication;
	using Cqrs.Ninject.Configuration;
	using Cqrs.Ninject.InProcess.CommandBus.Configuration;
	using Cqrs.Ninject.InProcess.EventBus.Configuration;
	using Northwind.Domain.Configuration;
	using Ninject.Modules;

	public class DomainConfiguration<THostModule>
			where THostModule : NinjectModule, new()
	{
		public virtual void Start()
		{
			NinjectDependencyResolver.ModulesToLoad.Add(new THostModule());
			NinjectDependencyResolver.ModulesToLoad.Add(new CqrsModule<ISingleSignOnToken, SingleSignOnTokenValueHelper>());
			NinjectDependencyResolver.ModulesToLoad.Add(new SimplifiedSqlModule<ISingleSignOnToken>());
			NinjectDependencyResolver.ModulesToLoad.Add(new InProcessEventBusModule<ISingleSignOnToken>());
			NinjectDependencyResolver.ModulesToLoad.Add(new InProcessCommandBusModule<ISingleSignOnToken>());
			NinjectDependencyResolver.ModulesToLoad.Add(new DomainNinjectModule());

			StartResolver();
		}

		protected virtual void StartResolver()
		{
			NinjectDependencyResolver.Start();
		}
	}

This particular project is created now, as it is a requirement, not for this part of the tutorial, but later on IF you choose to use an out-of-process message/service bus

### Prepare the WCF `Host` project

Create the following new project:
*  `Northwind.Domain.Host.Web` (Type: `ASP.NET Web Application`, using the `Empty` template)
  * References:
    * Northwind
    * Northwind.Domain
    * Northwind.Domain.Host
    * Northwind.Domain.Ninject
    * Northwind.ServiceHost.Ninject
    * System.Configuration
    * System.Runtime.Serialization
    * System.ServiceModel
  * NuGet Packages:
    * Cqrs
    * Cqrs.Ninject
    * Cqrs.Ninject.InProcess.CommandBus
    * Cqrs.Ninject.InProcess.EventBus
    * Ninject.Extensions.Wcf

Right click on the `Northwind.Domain.Host.Web` web project and (just like in step 2) select `Properties`. Under `Build Events` add the following to the `Post-build event command line`

	COPY $(ProjectDir)..\Northwind.ServiceHost.Ninject\system.serviceModel.serviceHostingEnvironment.config $(ProjectDir)
	COPY $(ProjectDir)..\Northwind.ServiceHost.Ninject\system.serviceModel.services.config $(ProjectDir)

In the `\aspnet-mvc\Northwind.ServiceHost.Ninject\` folder locate and open the `app.config` file. Copy the contents of the `<system.serviceModel>` node into the `Web.config` file in the `\aspnet-mvc\Northwind.Domain.Host.Web` folder.

Add your connection string to the web.config as an `appSetting` like follows:

	<add key="SqlDataStoreDbFileOrServerOrConnection" value="Data Source=.\MSSQLSERVER2014;Initial Catalog=Northwind;Integrated Security=True;Connection Timeout=30;"/>


Create a new folder `Configuration`, and add a new class `WebHostModule` and add the following content.

	using cdmdotnet.Logging;
	using cdmdotnet.Logging.Configuration;
	using Cqrs.Configuration;
	using Ninject.Modules;

	/// <summary>
	/// The <see cref="INinjectModule"/> for use with the domain package.
	/// </summary>
	public class WebHostModule : NinjectModule
	{
		public override void Load()
		{
			Bind<IConfigurationManager>()
				.To<ConfigurationManager>()
				.InSingletonScope();

			Bind<ILoggerSettings>()
				.To<LoggerSettingsConfigurationSection>()
				.InSingletonScope();

			RegisterLogger();
		}

		/// <summary>
		/// Register the <see cref="ILogger"/>
		/// </summary>
		protected virtual void RegisterLogger()
		{
			Kernel.Unbind<ILogger>();

			Bind<ILogger>()
				.To<ConsoleLogger>()
				.InSingletonScope();
		}
	}

Add another new class named `WebDomainConfiguration`  and add the following content:
	using Cqrs.Ninject.Configuration;
	using Ninject;
	using Ninject.Extensions.Wcf;
	using Northwind.Domain.Host.Configuration;

	public class WebDomainConfiguration : DomainConfiguration<WebHostModule>
	{
		#region Overrides of DomainConfiguration<WebHostModule>

		protected override void StartResolver()
		{
			// NinjectDependencyResolver.Start();
			var kernel = new StandardKernel();
			// This is only done so the follow Wcf safe method can be called. Otherwise use the commented out line above.
			NinjectDependencyResolver.Start(kernel, true);
			BaseNinjectServiceHostFactory.SetKernel(kernel);
		}

		#endregion
	}

Add a new class to the root folder of your new WCF ASP.NET Web Application named `WebHost` and add the following content:
	using Northwind.Domain.Host.Configuration;
	using Northwind.Domain.Host.Web.Configuration;

	public class WebHost : DomainHost<WebHostModule>
	{
		#region Overrides of DomainHost<WebHostModule>

		protected override DomainConfiguration<WebHostModule> GetDomainConfiguration()
		{
			return new WebDomainConfiguration();
		}

		#endregion

		protected override void Run()
		{
		}
	}

Your new WCF ASP.NET Web Application should be missing the Global Application Class (Global.asax) so add one. Open the `Global.asax.cs` and in the `Application_Start` method add the following content:

	using System;
	using System.Security;
	using cdmdotnet.Logging;
	using Cqrs.Ninject.Configuration;

	public class Global : System.Web.HttpApplication
	{
		protected void Application_Start(object sender, EventArgs e)
		{
			var host = new WebHost();
			host.Configure();
			host.Start();

			try
			{
				ILogger logger = NinjectDependencyResolver.Current.Resolve<ILogger>();

				if (logger != null)
				{
					NinjectDependencyResolver.Current.Resolve<ICorrelationIdHelper>().SetCorrelationId(Guid.Empty);
					logger.LogInfo("Application started.");
				}
			}
			catch { }
		}

		protected void Application_End(object sender, EventArgs e)
		{
			try
			{
				ILogger logger = NinjectDependencyResolver.Current.Resolve<ILogger>();

				if (logger != null)
				{
					NinjectDependencyResolver.Current.Resolve<ICorrelationIdHelper>().SetCorrelationId(Guid.Empty);
					logger.LogInfo("Application stopped.");
				}
			}
			catch { }
		}

		protected void Application_Error(object sender, EventArgs e)
		{
			try
			{
				Exception ex = Server.GetLastError();

				ILogger logger = NinjectDependencyResolver.Current.Resolve<ILogger>();
				Action<string, string, Exception> loggerFunction = logger.LogError;
				if (ex is SecurityException)
					loggerFunction = logger.LogWarning;

				loggerFunction("An error occurred.", null, ex);
			}
			catch { }
		}

		protected void Application_BeginRequest(object sender, EventArgs e)
		{
			try
			{
				ICorrelationIdHelper correlationIdHelper = NinjectDependencyResolver.Current.Resolve<ICorrelationIdHelper>();
				correlationIdHelper.SetCorrelationId(Guid.NewGuid());
			}
			catch (NullReferenceException) { }
		}

		protected void Application_AuthenticateRequest(object sender, EventArgs e)
		{
		}

		protected void Session_Start(object sender, EventArgs e)
		{
			// This is required otherwise the first call per new session will fail due to a WCF issue. This forces the SessionID to be created now, not after the response has been flushed on the pipeline.
			string sessionId = Session.SessionID;
		}

		protected void Session_End(object sender, EventArgs e)
		{
		}
	}

### Getting the Modelling extension updated and ready for the Host

As in the first step, navigate to the `Northwind.Models.uml` file located in the `Northwind.Models\ModelDefinition` folder.

At the beginning of line 5, which should contain the xml node `appliedStereotypesInternal` from step 1, replace the originally added xml node with the updated content from the xml file [code generation node 2](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Tutorial-0/code-generation-nodes-2.xml).

### Generate
Right click on the root level node in the UML Model Explorer and select "Generate Code". The new `Northwind.Domain.Host` will have the rest of the necessary host files generated for you.

![Set Up Code Generation](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Tutorial-0/Set-Up-Code-Generation.png)

### Compile and Run

Once compiled, you should now be able to start up the WCF Web Application. Once running, visit the url `/Orders_OrderService.svc` of the WCF Web Application.

If you get an error message similar to `Could not find a base address that matches scheme https for the endpoint with binding BasicHttpBinding. Registered base address schemes are [http].`, locate the following line in your web.config `<security mode="Transport" />` and remove it. This will disable HTTPS

### Adding a query service

From the UML Explorer:

* Add a new class named `OrderService` in the `Northwind\Domain\Orders\Services` node/package.
  * Add the `Service` stereotype from the properties dialog to class.
  * Under the `Service` stereotype:
    * Add the value `Orders` to the `Aggregate Root` property.
  * Add an operation named `GetAllOrders`
    * Add the `Service Method` stereotype from the properties dialog to class.
    * Set the `Return Type` to `Northwind::Domain::Orders::Order`
      * Set the `Multiplicity` to `*`

### Generate
Right click on the root level node in the UML Model Explorer and select "Generate Code". The new `Northwind.Domain.Host` will have the rest of the necessary host files generated for you.

![Set Up Code Generation](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Tutorial-0/Set-Up-Code-Generation.png)

### Writing your first bit of code
Locate the stub class `OrderService.cs` in the `Northwind.Domain\Northwind\Domain\Orders\Services` folder. Be specific not to open the `.generated.cs` file as this will be over-written the next time you regenerate all code. Replace the contents of the generated file with the follow:

	using System.Collections.Generic;
	using Cqrs.Repositories.Queries;
	using Cqrs.Services;
	using Northwind.Domain.Orders.Entities;
	using Northwind.Domain.Orders.Repositories.Queries.Strategies;

	public partial class OrderService 
	{
		partial void OnGetAllOrders(IServiceRequestWithData<Cqrs.Authentication.ISingleSignOnToken, OrderServiceGetAllOrdersParameters> serviceRequest, ref IServiceResponseWithResultData<IEnumerable<OrderEntity>> results)
		{
			// Define Query
			ICollectionResultQuery<OrderQueryStrategy, OrderEntity> query = QueryFactory.CreateNewCollectionResultQuery<OrderQueryStrategy, OrderEntity>();

			// Retrieve Data
			query = OrderRepository.Retrieve(query);
			IEnumerable<OrderEntity> orders = query.Result;

			results = new ServiceResponseWithResultData<IEnumerable<OrderEntity>>
			{
				State = ServiceResponseStateType.Succeeded,
				ResultData = orders
			};
		}
	}

That's it. That's all the data you need to write... a simple query with no methods. In the more advanced tutorials we'll show you how to write complex queries, but for now, this is all you have to write.

### Configuration updates

Finally, in the `web.config` file in the `Northwind.Web.Dashboard` project, replace the `system.serviceModel` nodes contents with the following (taking note to replace the `localhost:19759` value with the hostname and port of the WCF site):

	<system.serviceModel>
		<client>
			<endpoint name="HttpOrderService" address="http://localhost:19759/Orders_OrderService.svc" contract="Northwind.Domain.Orders.Services.IOrderService" binding="basicHttpBinding" />
		</client>
		<bindings>
			<customBinding>
				<binding closeTimeout="00:10:00" openTimeout="00:01:00" receiveTimeout="00:10:00" sendTimeout="00:01:00">
					<binaryMessageEncoding>
						<readerQuotas maxArrayLength="114748364" maxBytesPerRead="114748364" maxDepth="128" maxNameTableCharCount="114748364" maxStringContentLength="114748364" />
					</binaryMessageEncoding>
					<httpsTransport transferMode="Streamed" maxBufferPoolSize="114748364" maxBufferSize="114748364" maxReceivedMessageSize="114748364" />
				</binding>
				<binding name="AspSmsX2Soap12">
					<textMessageEncoding messageVersion="Soap12" />
					<httpsTransport />
				</binding>
			</customBinding>
			<basicHttpBinding>
				<binding transferMode="Streamed" maxBufferPoolSize="114748364" maxReceivedMessageSize="114748364" maxBufferSize="114748364" closeTimeout="00:10:00" openTimeout="00:10:00" receiveTimeout="00:10:00" sendTimeout="00:10:00">
					<readerQuotas maxDepth="32" maxStringContentLength="188192" maxArrayLength="600000000" maxBytesPerRead="4096" maxNameTableCharCount="16384" />
				</binding>
				<binding name="AspSmsX2Soap">
				</binding>
				<binding name="AspSmsX2Soap1" />
			</basicHttpBinding>
		</bindings>
		<diagnostics>
			<messageLogging logEntireMessage="true" logMessagesAtServiceLevel="true" logMessagesAtTransportLevel="true" logMalformedMessages="true" maxMessagesToLog="50000" maxSizeOfMessageToLog="4748364" />
		</diagnostics>
	</system.serviceModel>

### Sql updates

As the CS-CQRS has some base requirements to ensure a safe migration for existing system three new columns/fields need to be added to the `Orders` table:

	/* To prevent any potential data loss issues, you should review this script in detail before running it outside the context of the database designer.*/
	BEGIN TRANSACTION
	SET QUOTED_IDENTIFIER ON
	SET ARITHABORT ON
	SET NUMERIC_ROUNDABORT OFF
	SET CONCAT_NULL_YIELDS_NULL ON
	SET ANSI_NULLS ON
	SET ANSI_PADDING ON
	SET ANSI_WARNINGS ON
	COMMIT
	BEGIN TRANSACTION
	GO
	ALTER TABLE dbo.Orders ADD
		Rsn uniqueidentifier NOT NULL CONSTRAINT DF_Orders_Rsn DEFAULT newId(),
		SortingOrder int NOT NULL CONSTRAINT DF_Orders_SortingOrder DEFAULT 0,
		IsLogicallyDeleted bit NOT NULL CONSTRAINT DF_Orders_IsLogicallyDeleted DEFAULT 0
	GO
	ALTER TABLE dbo.Orders SET (LOCK_ESCALATION = TABLE)
	GO
	COMMIT

### Hooking the WCF application into the demo

Open the `OrdersController.cs` file in the `Northwind.Web.Dashboard\Controllers\OrdersController.cs` folder. Locate the `GetOrders` method and replace the body of the method with the following content:

			var orderServiceFactory = new HttpOrderServiceChannelFactory();

			IOrderService service = orderServiceFactory.CreateChannel();
			var request2 = new ServiceRequestWithData<ISingleSignOnToken, OrderServiceGetAllOrdersParameters>
			{
				AuthenticationToken = new SingleSignOnToken(),
				Data = new OrderServiceGetAllOrdersParameters()
			};

			// Act
			IServiceResponseWithResultData<IEnumerable<OrderEntity>> response = service.GetAllOrders(request2);

			IQueryable<OrderViewModel> orders = response.ResultData.Select(order => new OrderViewModel
			{
				CustomerID = order.CustomerId,
				OrderID = order.OrderId,
				EmployeeID = order.EmployeeId,
				OrderDate = order.OrderDate,
				ShipCountry = order.ShipCountry,
				ShipVia = order.ShipViaId,
				ShippedDate = order.ShippedDate,
				ShipName = order.ShipName,
				ShipAddress = order.ShipAddress,
				ShipCity = order.ShipCity,
				ShipPostalCode = order.ShipPostalCode

			}).AsQueryable();

			return orders;

### Compile and Run

Once compiled, you should now be able to start up the Northwind Dashboard Application. Once running, visit the url `/Home/ProductsAndOrders` of the Northwind Dashboard Application. Here you will see the orders and products are populating just as they did before... only now you are pulling data through the CS-CQRS platform... with minimal changes. At this point all other code still operates, and the new queries co-exist quite nicely.

### Tutorial 0 Step 4
You have now completed the third step of this tutorial. Your code is now ready for [step 4](https://github.com/Chinchilla-Software-Com/CQRS/wiki/Tutorial-0:-Step-4:-Replacing-the-save-operations).