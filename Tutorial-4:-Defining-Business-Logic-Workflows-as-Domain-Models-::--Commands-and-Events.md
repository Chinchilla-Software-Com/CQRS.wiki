### Domain Modelling
Domain modelling here is the process of taking a workflow diagram and defining attributes that tell Visual Studio the intent of objects and data like properties and data types.

## Commands and Events

Since `commands` and `events` are the core of any CQRS system, it's best to start with these two types of objects.

Referring back to our diagram from the previous step, we have two `commands` and four `events`:
* Commands
  * WithdrawFundsFromAtm
  * WithdrawFundsFromAccount
* Events
  * WithdrawFailedDueAmountLessThanZero
  * WithdrawValidated
  * WithdrawFailedDueInsufficientFunds
  * WithdrawFundsFromAccountSucceeded

![Business logic improved](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/My%20Bank%20ATM%20-%20Withdraw%20Fund%20-%204.png)

### To create a command
* Create classes for each command in the `Command` package. 
* Apply the `Command` stereotype.
* Add an `Attribute` names `Amount` and set the Type to `System::double`

### To create an event
* Create classes for each event in the `Event` package.
* Apply the `Event` stereotype.

![Adding New Command Classes](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Tutorial-3-Step-4.png)

![Adding an Amount property and applying the System:double Type](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Tutorial-3-Step-5.png)

![All commands and events](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/Tutorial-3-Step-6.png)