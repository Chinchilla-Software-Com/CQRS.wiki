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