Please check [Authenticating to Microsoft Graph](https://github.com/ivfranji/GraphManagedApi/wiki/Authenticating-to-Microsoft-Graph.md) for details on how to implement authentication provider.

This article explains how to search message based on specific subject and load attachment for it, if there is any.

```csharp

ExchangeServiceContext exchangeServiceContext = new ExchangeServiceContext(
                new TestAuthenticationProvider(),
                "TestGraphApp");

ExchangeService exchangeService = exchangeServiceContext["test@domain.com"];

// Filter messages with filter "Subject eq 'Hey!'"
SearchFilter isEqualTo = new SearchFilter.IsEqualTo(
    MessageObjectSchema.Subject,
    "Hey!");

MessageView msgView = new MessageView(10);

// Load attachment
msgView.PropertySet.Expand(MessageObjectSchema.Attachments);
foreach (Message msg in await exchangeService.FindItems(WellKnownFolderName.Inbox, msgView, isEqualTo))
{
    Console.WriteLine(
        "Subject: {0} - IsRead: {1}\r\n",
        msg.Subject,
        msg.IsRead);

    Console.WriteLine("Attachment:\r\n\tContentType: {0}\r\n\tName: {1}",
        msg.Attachments[0].ContentType,
        msg.Attachments[0].Name);
}

```

Output of this example is one message with subject "Hey!" and its attachment loaded:

```csharp

Subject: Hey! - IsRead: False

Attachment:
        ContentType: image/jpeg
        Name: myAttach.jpg

```