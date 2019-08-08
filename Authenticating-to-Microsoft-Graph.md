This article assumes that application has been registered in Azure. See this link for more information -> [Registering application](https://github.com/ivfranji/GraphManagedApi/wiki/Registering-Microsoft-Graph-App)

Once Azure Application has been setup and configured for consuming Graph Api, easiest was to authenticate is by implementing IAuthorizationProvider interface.

IAuthorizationProvider have following definition:

```csharp

/// <summary>
/// Authorization provider interface.
/// </summary>
public interface IAuthorizationProvider
{
    /// <summary>
    /// Create authentication header which will be used for authenticating requests.
    /// </summary>
    /// <returns></returns>
    Task<AuthenticationHeaderValue> GetAuthenticationHeader();

    /// <summary>
    /// Name of the provider.
    /// </summary>
    string Name { get; }
}

```

Simplest way to implement that interface is by consuming ADAL library -> https://www.nuget.org/packages/Microsoft.IdentityModel.Clients.ActiveDirectory/

Once nuget package has been installed in your project you can create custom IAuthorizationProvider for use against Exchange REST Api:

```csharp

internal class TestAuthenticationProvider : IAuthorizationProvider
{
    private string ResourceUri
    {
        get { return "https://graph.microsoft.com"; }
    }

    public async Task<AuthenticationHeaderValue> GetAuthenticationHeader()
    {
        string token = await this.GetToken();
        return new AuthenticationHeaderValue(
            "Bearer",
            token);
    }

    public string Name
    {
        get { return nameof(TestAuthenticationProvider); }
    }

    private async Task<string> GetToken()
    {
        string authority = $"https://login.microsoftonline.com/{AppConfig.TenantId}";
        AuthenticationContext context = new AuthenticationContext(authority);

        X509Certificate2 certFromStore = null;
        using (X509Store store = new X509Store(StoreLocation.CurrentUser))
        {
            store.Open(OpenFlags.ReadOnly);
            X509Certificate2Collection collection = store.Certificates.Find(
                X509FindType.FindByThumbprint,
                AppConfig.CertThumbprint,
                false);

            if (collection.Count == 1)
            {
                certFromStore = collection[0];
            }
        }

        if (certFromStore == null)
        {
            throw new ArgumentNullException("Certificate");
        }

        ClientAssertionCertificate cert = new ClientAssertionCertificate(
            AppConfig.ApplicationId.ToString(),
            certFromStore);

        AuthenticationResult token = await context.AcquireTokenAsync(
            this.ResourceUri,
            cert);

        return token.AccessToken;
    }
}

```

These should be values for AppConfig keys:

1. AppConfig.TenantId -> Guid of your Office 365 tenant,
2. AppConfig.CertThumbprint -> Certificate thumbprint retrieved while configuring Application manifest in Azure,
3. AppConfig.ApplicationId -> Guid of your application on Azure (Application ID)

Once interface implemented it can be used to provide authorization to the service:

```csharp

ExchangeServiceContext context = new ExchangeServiceContext(
  new TestAuthenticationProvider(), 
  "MyUserAgent");

ExchangeService exchangeService = context["testmailbox@domain.com"];

```