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
