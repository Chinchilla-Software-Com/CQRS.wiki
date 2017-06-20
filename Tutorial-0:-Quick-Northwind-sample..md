If you are wanting an in-depth run over how best to utilise the framework head over to [Tutorial 1](https://github.com/Chinchilla-Software-Com/CQRS/wiki/Tutorial-1:-Starting-a-new-project.).

This very basic sample project for this specific tutorial the popular Northwind database (https://www.microsoft.com/en-us/download/details.aspx?id=23654) example. This sample project starts off with an existing sample (taken from Telerik). Systematically we'll replace the entity framework back-end (this is not focusing at all on the front end) with a CQRS.NET scalable back-end.

To start:
### Check out the code and navigate to the [/NorthwindDemo/original-modified](https://github.com/Chinchilla-Software-Com/CQRS/tree/master/NorthwindDemo/original-modified) folder.
### Install Visual Studio Requirements

Refer to [Tutorial: Install Visual Studio requirements
](https://github.com/Chinchilla-Software-Com/CQRS/wiki/Tutorial:-Install-Visual-Studio-requirements)

### Open the `aspnet-mvc\northwind.sln` solution.
Add a new `Moddeling Project` to the solution, named `Northwind.Models`
![Adding Models Project](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Tutorial-0/Adding-Models-Project.png)

Locate the UML Model Explorer. 

Start by adding some system level required packages:
* Cqrs
  * Authentication
  * Entities
  * Repositories
    * Queries
      * SortParameter
* System
  * Collections
    * Generic

Cqrs and System are models mapping to .net framework requirements and the core Cqrs package requirements.

Now add a package named `Northwind` that will hold our domain models. At this point you should note that these node and all child nodes will map to namespaces within your code. Changing the names of this node will change the namespaces of all the generated code.

![Add Required Packages](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Tutorial-0/Add-Required-Packages.png)

Rename the root level node to an empty string. This is required otherwise the `System` node/package doesn't match the .net `System` namespace.

![Rename Root Package](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Tutorial-0/Rename-Root-Package.png)

Now add the following classes under the `System` node/package:
* DateTime
* decimal
* double
* Guid
* long
* short
* Type

![Add Required System Classes](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Tutorial-0/Add-Required-System-Classes.png)

Now add the following classes under the `Cqrs\Entities` node/package, with the following child properties:
* DateRange
  * From (Type: `System::DateTime`)
  * To (Type: `System::DateTime`)
  * IsFromInclusive (Type: `Boolean`)
  * IsToInclusive (Type: `Boolean`)
* Range (Add a Template Parameter `TPrimitive`)
  * From (Type: `TPrimitive`)
  * To (Type: `TPrimitive`)
  * IsFromInclusive (Type: `Boolean`)
  * IsToInclusive (Type: `Boolean`)

Now add the following enumeration under the `Cqrs\Repositories\Queries\SortParameter` node/package, with the following literals:
* SortParameterDirectionType
  * Ascending
  * Descending

Now add the following class under the `Cqrs\Repositories\Queries` node/package, with the following child properties:
* SortParameter (Add a Template Parameter `TSortBy`)
  * Direction (Type: `Cqrs::Repositories::Queries::SortParameter::SortParameterDirectionType`)
  * SortBy (Type: `TSortBy`)

![Add Required Cqrs Classes](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Tutorial-0/Add-Required-Cqrs-Classes.png)

Now add the following class under the `Cqrs\Authentication` node/package, with the following child properties:
* ISingleSignOnToken
  * DateIssued (Type: `System::DateTime`)
  * TimeOfExpiry (Type: `System::DateTime`)
  * Token (Type: `String`)

![Add Required Authentication Classes](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Tutorial-0/Add-Required-Authentication-Classes.png)

### Adding  class library projects

Add the following new class library projects to the solution:
* Northwind
  * References:
    * System.Data.Linq
    * System.Runtime.Serialization
    * System.ServiceModel
  * NuGet Packages:
    * Cqrs
* Northwind.Domain
  * References:
    * Northwind
    * System.Runtime.Serialization
    * System.ServiceModel
  * NuGet Packages:
    * Cqrs
    * cdmdotnet.AutoMapper
* Northwind.Domain.Ninject
  * References:
    * Northwind
    * Northwind.Domain
    * System.Configuration
  * NuGet Packages:
    * Cqrs
    * Cqrs.Ninject
* Northwind.ServiceHost.Ninject
  * References:
    * Northwind
    * System.Runtime.Serialization
    * System.ServiceModel
  * NuGet Packages:
    * Cqrs
    * Cqrs.Ninject.ServiceHost

### Getting the Modelling extension installed and ready

Now search for the NuGet package `Cqrs.Modelling` and add it to the solution. This will automatically start the installer for the modelling project, a requirement to continue. Close Visual Studio. 
Navigate to `Northwind.Models.uml` file located in the `` folder.

At the beginning of line 5, which should contain an xml node `profileInstances`, add the new node from the xml file [code generation node](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Tutorial-0/code-generation-nodes.xml). This is the fastest way of adding all the code generation settings. If you are interested in see what is added, right click on the top level package/node in the UML Explorer and select `Set Up Code Generation`

![Set Up Code Generation](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Tutorial-0/Set-Up-Code-Generation.png)

### Adding in the `Domain`

Open the "Properties" dialog of the root node and add the `Text Template Bindings` and `Cqrs Profile` profiles from the list of Profiles. 

Now add a package named `Domain` under the `Northwind` node/package, that will hold our domain models.

Navigate to the `Domain` node and open the "Properties" dialog. Add the `Domain` stereotype. Expanding this stereotype will show you several configuration options that will be applied to all domain code. For the sake of this example we will be using the `Simplified Sql` technology for `Entity Persistence` and `Event Store Persistence`, as well as the standard built-in framework components. You may need to change the settings of the `Entity Persistence` and `Event Store Persistence` settings to `Simplified Sql`.

![Domain Stereotypes](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Tutorial-0/Domain-Stereotypes.png)

### Compile and Run
At this point you should be able to compile the solution and run the sample website seeing the Northwind dashboard. Any issues here are most likely related to the database connection string for entity framework.

### Generate
Right click on the root level node in the UML Model Explorer and select "Generate Code". This will automatically generate all the core level code necessary for you. No need to mash a keyboard to code things that should be done for you. Here is where you will see how using this platform will save you hours of work.

![Set Up Code Generation](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Tutorial-0/Set-Up-Code-Generation.png)

![](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Example-1-Step-1-4.png)

### Configuration Updating

Once the code generate is completed:

Navigate to the `\Northwind.Domain.Ninject\Northwind\Configuration` folder

Create a new class `BaseModule` and include the following code to complete the `Ninject` configuration (later we'll explain why we leave the final running configuration up to you).

	using cdmdotnet.Logging;
	using cdmdotnet.Logging.Configuration;
	using Ninject.Modules;

	namespace Northwind.Configuration
	{
		public class BaseModule : NinjectModule
		{
			public override void Load()
			{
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
	}

Add the following Project references packages:
  * Northwind
  * Northwind.Domain
  * Northwind.Domain.Ninject

Add the following NuGet packages:
  * Cqrs
  * Cqrs.Ninject
  * Cqrs.Ninject.InProcess.CommandBus
  * Cqrs.Ninject.InProcess.EventBus
  * Ninject.MVC3

Next, navigate to the `Northwind.Web.Dashboard\App_Start\NinjectWebCommon.cs` file.
Add the following namespaces `System.Web.Mvc`, `Northwind.Domain.Configuration`, `Northwind.Configuration`, `Cqrs.Authentication`, `Cqrs.Ninject.Configuration`, `Cqrs.Ninject.InProcess.CommandBus.Configuration`, `Cqrs.Ninject.InProcess.EventBus.Configuration` and `NinjectDependencyResolver = Ninject.Web.Mvc.NinjectDependencyResolver`

Replace the `internal static void RegisterServices(IKernel kernel)` method with the following content:

			Cqrs.Ninject.Configuration.NinjectDependencyResolver.ModulesToLoad.Clear();

			// Base Module
			Cqrs.Ninject.Configuration.NinjectDependencyResolver.ModulesToLoad.Add(new BaseModule());

			// Core Module
			Cqrs.Ninject.Configuration.NinjectDependencyResolver.ModulesToLoad.Add(new CqrsModule<ISingleSignOnToken, SingleSignOnTokenValueHelper>());
			// Event Store Module
			Cqrs.Ninject.Configuration.NinjectDependencyResolver.ModulesToLoad.Add(new SimplifiedSqlModule<ISingleSignOnToken>());
			// Command Bus Module
			Cqrs.Ninject.Configuration.NinjectDependencyResolver.ModulesToLoad.Add(new InProcessCommandBusModule<ISingleSignOnToken>());
			// Event Bus Module
			Cqrs.Ninject.Configuration.NinjectDependencyResolver.ModulesToLoad.Add(new InProcessEventBusModule<ISingleSignOnToken>());
			// Domain Core Module
			Cqrs.Ninject.Configuration.NinjectDependencyResolver.ModulesToLoad.Add(new DomainNinjectModule());
			Cqrs.Ninject.Configuration.NinjectDependencyResolver.Start(kernel, true);

			// Tell ASP.NET MVC 3 to use our Ninject DI Container 
			DependencyResolver.SetResolver(new NinjectDependencyResolver(kernel));

In the `web.config` file in the root of the website, location the `EditingEnabled` appSetting and change the value to `true`. This will enable us to demonstrate both reading and editing data.

You should be able to compile the solution and run the sample website again. Nothing will have changed visually, but the core of the Cqrs platform is now running.

### Tutorial 0 Step 2
You have now completed the first tutorial. Your code is now ready for [step 2](https://github.com/Chinchilla-Software-Com/CQRS/wiki/Tutorial-0:-Step-2:-Adding-the-Northwind-Orders-table).