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



### Tutorial 0 Step 4
You have now completed the third step of this tutorial. Your code is now ready for step 4.