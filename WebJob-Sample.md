# Your Azure micro-service application

Congratulations! You've created a project. You can launch and publish your app once you've configured it using the instructions below.

### CONFIGURE YOUR APP FOR LOCAL DEVELOPMENT

_Use the same connection string for all files below._

1. RestAPI - web.config
    1. Set the Azure Service Bus connection string for application settings "Cqrs.Azure.CommandBus.ConnectionString".
    1. Set the Azure Service Bus connection string for application settings "Cqrs.Azure.EventBus.ConnectionString".
    1. Set the SQL Server connection string for connection string named "Logs".
    1. Set the SQL Server connection string for connection string named "DataStore"
    1. Set the SQL Server connection string for connection string named "EventStore"
1. MicroKernel - app.config
    1. Set the Azure Service Bus connection string for application settings "Cqrs.Azure.CommandBus.ConnectionString".
    1. Set the Azure Service Bus connection string for application settings "Cqrs.Azure.EventBus.ConnectionString".
    1. Set the SQL Server connection string for connection string named "Logs".
    1. Set the SQL Server connection string for connection string named "DataStore"
    1. Set the SQL Server connection string for connection string named "EventStore"
    1. Set the Storage Account connection string for connection string named "AzureWebJobsDashboard"
    1. Set the Storage Account connection string for connection string named "AzureWebJobsStorage"
1. WcfAPI - web.config
    1. Set the Azure Service Bus connection string for application settings "Cqrs.Azure.CommandBus.ConnectionString".
    1. Set the Azure Service Bus connection string for application settings "Cqrs.Azure.EventBus.ConnectionString".
    1. Set the SQL Server connection string for connection string named "Logs".
    1. Set the SQL Server connection string for connection string named "DataStore"
    1. Set the SQL Server connection string for connection string named "EventStore"
1. Execute the following SQL scripts:
    1. Run SQL scripts:
        1. \MicroServices\tools\ConversationSummary.sql
        1. \MicroServices\tools\Credentials.sql
        1. \MicroServices\tools\Messages.sql
        1. \MicroServices\tools\Users.sql
    1. Run CQRS SQL scripts:
        1. \MicroServices\tools\Create-Log-Table.sql
        1. \MicroServices\tools\EventStoreTable-SqlServer.sql
1. Compile all projects.
1. Run the MicroKernel console app first and leave it running. In Azure this runs as a WebJob.
    1. By default the application setting "CreateTestData" in MicroKernel - app.config is set to true, which means each time the app is started all data will be flushed and re-populated.
1. Start/visit the UI website.

### CONFIGURE YOUR APP FOR DEPLOYMENT TO AZURE

1. Create a new Azure SQL Database:
    1. Run SQL scripts:
        1. \MicroServices\tools\ConversationSummary.sql
        1. \MicroServices\tools\Credentials.sql
        1. \MicroServices\tools\Messages.sql
        1. \MicroServices\tools\Users.sql
    1. Run CQRS SQL scripts:
        1. \MicroServices\tools\Create-Log-Table.sql
        1. \MicroServices\tools\EventStoreTable-SqlServer.sql
1. Create an new instance of Azure Service Bus
1. Create a Azure Storage Account
1. Create Website/App Service 
    1. Set WebSockets to On
![Site Settings](https://chinchilla-software-com.github.io/CQRS/wiki/Chat/SiteSettings.png)
    1. Set Always On to On
    1. Set ARR Affinity to Off
    1. Add Azure Service Bus connection strings in App settings: 
![Application Settings](https://chinchilla-software-com.github.io/CQRS/wiki/Chat/ApplicationSettings.png)
        1. Cqrs.Azure.CommandBus.ConnectionString
        1. Cqrs.Azure.EventBus.ConnectionString
    1. Add Azure Storage Account connection strings for the Azure WebJob: 
![Connection String Settings](https://chinchilla-software-com.github.io/CQRS/wiki/Chat/ConnectionStringSettings.png)
        1. AzureWebJobsDashboard
        1. AzureWebJobsStorage
    1. Add database connection strings: 
        1. DataStore
![Connection String Settings](https://chinchilla-software-com.github.io/CQRS/wiki/Chat/ConnectionStringSettings.png)
        1. EventStore
        1. Logs
    1. Add virtual folders:
If you get the following error while publishing to Azure
_"Web deployment task failed. (Creating a new application is not supported by this server environment.)"_
Confirm the below virtual applications are correctly setup first.
![Virtual Directory Settings](https://chinchilla-software-com.github.io/CQRS/wiki/Chat/VirtualDirectorySettings.png)
        1. /Chat
            1. Directory: "site\wwwroot"
            1. Application turned Off
        1. /Chat/UI
            1. Directory: "site\UI"
            1. Application turned On
        1. /Chat/RestAPI
            1. Directory: "site\RestAPI"
            1. Application turned On
        1. /Chat/WcfAPI
            1. Directory: "site\WcfAPI"
            1. Application turned On
1. Update the follow files with the above app settings and connection strings so you can run you application locally:
    1. RestAPI\web.config
    1. WcfAPI\web.config
    1. WcfAPI.Tests\app.config
    1. MicroKernel\app.config
1. Make sure you start the micro-kernel (it's a console application) first.
    1. The app setting CreateTestData control if the database gets cleared/flushed of all data and populated with fresh data each time it starts. Change this to false if you want to.

### DEPLOY

- Open the WebDeploy.pubxml WebDeploy publishing profiles in each project and replace any reference to cqrs-chat with the name of your Azure App Service created in step 4 of Configure you app.
- Publish the following project to Azure using the provided WebDeploy publishing profiles:
    - Chat.RestAPI
    - Chat.WcfAPI
    - Chat.UI
    - Chat.MicroKernel