### Tutorial 0 Step 2
If you missed it, this is the third step, following on from [step 2](https://github.com/Chinchilla-Software-Com/CQRS/wiki/Tutorial-0:-Step-2:-Adding-the-Northwind-Orders-table).

### To start:
Check out the code and navigate to the `/NorthwindDemo/step-2` folder.

### The plan
This tutorial will demonstrate how to have a separated back-end. This will be in the form of a separate website that is communicated with via WCF. This simulates how you can use a cloud provider like [Microsoft Azure](https://azure.microsoft.com/en-us/) and [Azure websites/app](https://azure.microsoft.com/en-us/services/app-service/web/) to scale up your back-end as required. The rest of this tutorial will not go into how you scale [Azure websites/app](https://azure.microsoft.com/en-us/services/app-service/web/), there is much better advise available using Google to research that topic.

### Prepare new WCF projects
To prepare your solution for WCF we need to create some new projects. These project will be collectively called the `host` system. To start, the following new project:
*  `Northwind.Domain.Host` (Type: `class library`)
  * References:
    * Northwind
    * Northwind.Domain
    * Northwind.Domain.Ninject
    * System.Configuration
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
		public void Start()
		{
			NinjectDependencyResolver.ModulesToLoad.Add(new THostModule());
			NinjectDependencyResolver.ModulesToLoad.Add(new CqrsModule<ISingleSignOnToken, SingleSignOnTokenValueHelper>());
			NinjectDependencyResolver.ModulesToLoad.Add(new SimplifiedSqlModule<ISingleSignOnToken>());
			NinjectDependencyResolver.ModulesToLoad.Add(new InProcessEventBusModule<ISingleSignOnToken>());
			NinjectDependencyResolver.ModulesToLoad.Add(new InProcessCommandBusModule<ISingleSignOnToken>());
			NinjectDependencyResolver.ModulesToLoad.Add(new DomainNinjectModule());

			NinjectDependencyResolver.Start();
		}
	}


### Tutorial 0 Step 4
You have now completed the third step of this tutorial. Your code is now ready for step 4.