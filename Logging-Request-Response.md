Library support logging of requests and responses. There are several logging flags that can be specified against ExchangeService object and logging infra lives in Microsoft.Graph.Logging namespace:

```csharp

LogFlag.None
LogFlag.Request
LogFlag.RequestHeaders
LogFlag.Response
LogFlag.ResponseHeaders
LogFlag.All

```

Here is simple example of Microsoft.Graph.Logging.ILogWriter implementation which prints out data to console:

```csharp

/// <summary>
/// Default log writer.
/// </summary>
internal class MyLogWriter : ILogWriter
{
    /// <summary>
    /// Lazy singleton instance.
    /// </summary>
    private static Lazy<MyLogWriter> instance = new Lazy<MyLogWriter>(() => new MyLogWriter());

    /// <summary>
    /// Text writer.
    /// </summary>
    private readonly TextWriter textWriter;

    /// <summary>
    /// Create new instance of <see cref="DefaultLogWriter"/>
    /// </summary>
    private MyLogWriter()
    {
        this.LoggingEnabled = false;
        this.LogFlag = LogFlag.None;
        this.textWriter = Console.Out;
    }

    /// <summary>
    /// Lazy public instance.
    /// </summary>
    public static Lazy<MyLogWriter> Instance
    {
        get { return MyLogWriter.instance; }
    }

    ///<inheritdoc cref="ILogWriter.Log"/>
    public Task Log(string logType, string logMessage)
    {
        this.textWriter.Write(logMessage);
        return Task.FromResult(0);
    }

    ///<inheritdoc cref="ILogWriter.LoggingEnabled"/>
    public bool LoggingEnabled { get; set; }

    ///<inheritdoc cref="ILogWriter.LogFlag"/>
    public LogFlag LogFlag { get; set; }
}

```

Once Microsoft.Graph.Logging.ILogWriter is implemented, like in example above, it can be associated with ExchangeService:

```csharp

ExchangeServiceContext exchangeServiceContext = new ExchangeServiceContext(
    new TestAuthenticationProvider(),
    "TestGraphApp");

ExchangeService exchangeService = exchangeServiceContext["user@domain.com"];

// Below will log responses through MyLogWriter implementation of ILogWriter
exchangeService.LogWriter = new MyLogWriter();
exchangeService.LoggingEnabled = true;
exchangeService.LogFlag = LogFlag.Response;

foreach (MailFolder mailFolder in 
          exchangeService.FindFolders(WellKnownFolderName.MsgFolderRoot, new MailFolderView()).Result)
{
    Console.WriteLine("{0}\r\n", mailFolder.DisplayName);
}

```

Example output from MyLogWriter implementation for above request:

[[https://raw.githubusercontent.com/wiki/ivfranji/GraphManagedApi/Images/LoggingExample.png|alt=octocat]]