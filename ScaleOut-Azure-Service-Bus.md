###Template
There is a template included for ScaleOut over Azure Service Bus. Choose `add new item` and then navigate to `XSockets.NET 5` and choose `AzureServiceBusScaleOut`

###Connection String
Login to [Azure](http://manage.windowsazure.com) and get your connection string from the service bus tab. Create a new service bus namespace if needed.
    
    <appSettings>
        <add key="Microsoft.ServiceBus.ConnectionString" 
        value="Endpoint=sb://[namespace].servicebus.windows.net; SharedSecretIssuer=owner;SharedSecretValue=someSecret"/>
    </appSettings>

###ServerId for Azure Service Bus
To only get messages form other servers we have to add a unique id for the server.
Below we use a GUID, but it can be any unique string.
    
    <add key="XSockets.ScaleOut.ServerId" value="BBD891F7-DD8D-4FBE-B2F5-57C29D55AEAA" /> 
        