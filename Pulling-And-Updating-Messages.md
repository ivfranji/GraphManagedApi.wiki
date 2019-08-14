Please check [Authenticating to Microsoft Graph](https://github.com/ivfranji/GraphManagedApi/wiki/Authenticating-to-Microsoft-Graph.md) for details on how to implement authentication provider.

Below is simple example how to pull top 10 items from Inbox folder and invert their IsRead flag:

```csharp
ExchangeServiceContext exchangeServiceContext = new ExchangeServiceContext(
                new TestAuthenticationProvider(),
                "TestGraphApp");

ExchangeService exchangeService = exchangeServiceContext["test@domain.com"];
foreach (Message msg in await exchangeService.FindItems(WellKnownFolderName.Inbox, new MessageView(10)))
{
    Console.WriteLine(
        "Subject: {0} - IsRead: {1}\r\n",
        msg.Subject,
        msg.IsRead);

    msg.IsRead = !msg.IsRead;
    await msg.UpdateAsync();
}

```

msg.UpdateAsync() will send request to the server and update property bag with new values returned from the server.