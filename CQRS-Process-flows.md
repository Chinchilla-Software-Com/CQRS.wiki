#Process Flows

The first step in working with the CQRS nuget packages is understanding the ideal work/process flow, that is, how a request should flow a CQRS system; what steps, modules and class a request should travel through from start to end.

##E.D.A. via S.O.A.

This article will discuss the idea of having a micro service based event driven architecture driving a service orientated architecture A.P.I... or end-point for a domain. This means that *requests* to the domain to modify state are asynchronous. At a high level, you start by making a request for state to be changed, receive a token for that request, and then await a response, or several responses, with a matching token.

##Diagram
![Process flow](https://raw.githubusercontent.com/cdmdotnet/CQRS/master/wiki/Process-flow.png)

###Step 1 - A.P.I. - Call made

###Step 2 - A.P.I. - Request authorised

###Step 3 - A.P.I. - Create service request

###Step 4 - A.P.I. - Send service request to service layer
Maybe via WCF.

###Step 5 - Service Layer - Create new command

###Step 6 - Service Layer - Publish command
* Send the command to the command bus.

###Step 7 - Domain - Create command handler
* The command is received from the command bus. 
* The corresponding command handler (only one can exist) is instantiated to handle the command. 
* The command is passed into the command handler for processing. 

###Step 8 - Domain - Validate command
* The command is validated to make sure it adheres to basic requirements such as required fields are provided, strings match certain criteria, such as being an email address.

###Step 9 - Domain - Create aggregate
* An instance of an aggregate is created and instantiated.

###Step 10 - Domain - Rehydrate aggregate
* If the command is intended to change the state of an instance of an existing aggregate, the aggregate is rehydrated.

###Step 11 - Domain - Apply command
* The command is applied. Business logic and rules are evaluated, **state is not changed**.

###Step 11.1 - Domain - Create new event
* Depending on the work flow taken based on your business logic and the commands values, one or more events are created.

###Step 12 - Domain - Publish event
* Send the event to the event bus.

###Step 12.1 - Domain - Apply event to aggregate
* The event is applied to the aggregate, here the state if the aggregate is finally updated.

###Step 13 - Domain - Create event handler(s)
* The event is received from the event bus. 
* The corresponding event handler(s) are instantiated to handle the event. 
* The event is passed into each event handler for processing. 

###Step 14 - Domain - Apply event
* Such as updating a projection.

###Step 14.1 - Domain Edge - Republish event to an external system
* Such as publishing to front-end client via web-sockets.

## Aggregate command application.

The hardest concept for people to grasp is the notion that evaluating business logic means you **DO NOT** modify state. State changes are made when you apply the event to the aggregate. At the same time, business logic **CANNOT** exist in the method that applies the event nor in event handlers. In most cases (huge generalisation here) this means no switch or if statements... as that denotes business logic.

The reason state changes are only made when the event is applied to the aggregate, not when the command is handled by the aggregate, is so event re-hydration can occur. If state changes where made when you apply the command, then you wouldn't be able to re-hydrate the aggregate using events.

In some cases, especially with CRUD based systems, this means your command handler will have one line of code... raising the event that the command was handled.

## Exception Handling
**Exceptions are not raised when processing a command**.

That's golden rule number one. Instead of raising an exception, raise an event saying something specific happened. This is not a generic event, but a specific event. As an example, if an A.T.M. was built CQRS if you requested a withdraw of $1,000 from an account with only $200 in available funds you would raise an event such as *"WithdrawFailedDueInsufficentFunds"*. Note that this isn't some generic event where you set a message property, this is a specific event.