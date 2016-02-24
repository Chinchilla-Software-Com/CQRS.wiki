Our example project for the tutorial series is a bank teller and ATM machine. This sample project will allow you to create an account with a teller, view your accounts and withdraw money from the ATM. All rather simple.

To start:
### Check out the code and navigate to the /Step 1 folder.
### Install Visual Studio Requirements

Please note that if you do not have a version of Visual Studio compatible with the Modeling SDK mentioned below, you can still use the Cqrs framework, however you won't have the Visual Studio graphical interface, and more code will have to be written by hand. For the sake of this tutorial we are demonstrating how the whole platform can save you time, so the Visual Studio graphical interface will be heavily used. Everything still ends up as c-sharp code, so you can still write the code by hand and look to the code from the next step in the tutorial.

Ensure you have a version of Visual Studio that supports UML Class diagrams (see https://msdn.microsoft.com/en-us/library/hh871439.aspx#VersionSupport). If your version is not supported you cannot use the graphical interface for defining your models and must write all the code by hand.

Ensure you have the Modeling SDK for Microsoft Visual Studio installed (see https://www.microsoft.com/en-us/download/details.aspx?id=48148)

### Open the MyCompany.MyProject.sln solution.
Locate the UML Model Explorer. Here you will see three nodes, Cqrs, MyCompany and System. Cqrs and System are models mapping to .net framework requirements and the core Cqrs package requirements. Inside the MyCompany node you will find a MyProject node. At this point you should be able to visualise how these match to recommended conventions for namespacing your code. Changing the names of these node will change the namespaces of all the generated code.

If you navigate to the "Domain" node and open the "Properties" dialog you will see the "Domain" stereotype has been applied. Expanding this stereotype will show you several configuration options that will be applied to all domain code. For the sake of this example we will be using an in-process persistence layer (i.e. no database) and the standard built-in 
framework components.

![](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Example-1-Step-1-1.png)

### Compile and Run
At this point you should be able to compile the solution and run the sample website seeing the below simple message.

![](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Example-1-Step-1-2.png)

### Generate
Right click on the root level node in the UML Model Explorer and select "Generate Code". This will automatically generate all the core level code necessary for you. No need to mash a keyboard to code things that should be done for you. Here is where you will see how using this platform will save you hours of work.

![](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Example-1-Step-1-3.png)

![](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Example-1-Step-1-4.png)

### Configuration Updating

Once the code generate is completed:

Navigate to the `\MyCompany.MyProject.Domain.Ninject\MyCompany\MyProject\Configuration` folder

Create a new class `BaseModule` and include the following code to complete the `Ninject` configuration (later we'll explain why we leave the final running configuration up to you).

	using cdmdotnet.Logging;
	using cdmdotnet.Logging.Configuration;
	using Ninject.Modules;

	namespace MyCompany.MyProject.Configuration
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

Next, navigate to the `MyCompany.MyProject.Web.Mvc\App_Start\NinjectWebCommon.cs` file.
Add the following namespaces
`MyCompany.MyProject.Domain.Configuration` and `MyCompany.MyProject.Configuration`

Replace the `internal static void RegisterServices(IKernel kernel)` method with the following content:

			Cqrs.Ninject.Configuration.NinjectDependencyResolver.ModulesToLoad.Clear();

			// Base Module
			Cqrs.Ninject.Configuration.NinjectDependencyResolver.ModulesToLoad.Add(new BaseModule());

			// Core Module
			Cqrs.Ninject.Configuration.NinjectDependencyResolver.ModulesToLoad.Add(new CqrsModule<ISingleSignOnToken, SingleSignOnTokenValueHelper>());
			// Event Store Module
			Cqrs.Ninject.Configuration.NinjectDependencyResolver.ModulesToLoad.Add(new InProcessEventStoreModule<ISingleSignOnToken>());
			// Command Bus Module
			Cqrs.Ninject.Configuration.NinjectDependencyResolver.ModulesToLoad.Add(new InProcessCommandBusModule<ISingleSignOnToken>());
			// Event Bus Module
			Cqrs.Ninject.Configuration.NinjectDependencyResolver.ModulesToLoad.Add(new InProcessEventBusModule<ISingleSignOnToken>());
			// Domain Core Module
			Cqrs.Ninject.Configuration.NinjectDependencyResolver.ModulesToLoad.Add(new DomainNinjectModule());
			Cqrs.Ninject.Configuration.NinjectDependencyResolver.Start(kernel, true);

			// Tell ASP.NET MVC 3 to use our Ninject DI Container 
			DependencyResolver.SetResolver(new NinjectDependencyResolver(kernel));

You should be able to compile the solution and run the sample website again. Nothing will have changed visually, but the core of the Cqrs platform is now running.

### Tutorial 2
You have now completed the first tutorial. Your code is now ready for tutorial 2.