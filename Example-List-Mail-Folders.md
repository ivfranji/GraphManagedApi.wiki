Here is simple example how to get list of mail folders from MsgFolderRoot:

```csharp

ExchangeServiceContext exchangeServiceContext = new ExchangeServiceContext(
    new TestAuthenticationProvider(),
    "TestGraphApp");

ExchangeService exchangeService = exchangeServiceContext["user@domain.com"];
foreach (MailFolder mailFolder in 
          exchangeService.FindFolders(WellKnownFolderName.MsgFolderRoot, new MailFolderView()).Result)
{
    Console.WriteLine("{0}\r\n", mailFolder.DisplayName);
}

```

Output:

[[https://raw.githubusercontent.com/wiki/ivfranji/GraphManagedApi/Images/TestAppOutput.png|alt=octocat]]