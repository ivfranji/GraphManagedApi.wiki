In order to interact with Microsoft Graph, first thing that has to be done is registering custom application within Azure AD and giving permission to application.

Navigate to https://portal.azure.com and once logged in select "Azure Active Directory" -> "App Registration" -> "New application registration":

[[https://raw.githubusercontent.com/wiki/ivfranji/GraphManagedApi/Images/AppRegistration1.png|alt=octocat]]

[[https://raw.githubusercontent.com/wiki/ivfranji/GraphManagedApi/Images/AppRegistration2.png|alt=octocat]]

Choose name and redirect URL for your application and click "Register":

[[https://raw.githubusercontent.com/wiki/ivfranji/GraphManagedApi/Images/AppRegistration3.png|alt=octocat]]

Once application registered it will bring you to the "Application" view:

[[https://raw.githubusercontent.com/wiki/ivfranji/GraphManagedApi/Images/AppRegistration4.png|alt=octocat]]

Assign permission to the application. This example will "Application Permission" where application will perform requests on behalf of the user. This is pretty much same as EWS Managed API impersonation, however, it gives you mora granular control what application can do:

[[https://raw.githubusercontent.com/wiki/ivfranji/GraphManagedApi/Images/AppPermission1.png|alt=octocat]]

[[https://raw.githubusercontent.com/wiki/ivfranji/GraphManagedApi/Images/AppPermission2.png|alt=octocat]]

[[https://raw.githubusercontent.com/wiki/ivfranji/GraphManagedApi/Images/AppPermission3.png|alt=octocat]]

Select which ever permission you would like to give to your application. This example will give application ability to Read/Write/Send email in users mailbox.

[[https://raw.githubusercontent.com/wiki/ivfranji/GraphManagedApi/Images/AppPermission4.png|alt=octocat]]

Since application is using "Application Permission", adminitrator must grant consent for tenant:

[[https://raw.githubusercontent.com/wiki/ivfranji/GraphManagedApi/Images/AppPermission5.png|alt=octocat]]

Final step is to create key credentials for application and update manifest to use those credentials. 

Below is PowerShell function that can generate certificate and output manifest for application:

```powershell

function New-MicrosoftGraphCertificate
{
  param
  (
    [Parameter(Mandatory = $true)]
    [ValidateNotNullOrEmpty()]
    [string]
    $Name
  )

  Begin
  {
    $runAsAdmin = ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator);
    if (-not $runAsAdmin)
    {
      throw "Please run command in elevated prompt.";
    }
  }

  Process
  {
    $exportPath = "C:\Temp";
    $certificateLocation = "Cert:\LocalMachine\My";

    if (-not (Test-Path -Path $exportPath))
    {
      New-Item -ItemType Directory -Path $exportPath | Out-Null;
    }

    $certificate = New-SelfSignedCertificate -CertStoreLocation $certificateLocation -DnsName $Name -Provider "Microsoft Enhanced RSA and AES Cryptographic Provider";

    $certificateThumbprint = $certificate.Thumbprint;  
    $certificateRawData = $certificate.RawData;
    $certificateBase64 = [Convert]::ToBase64String($certificateRawData);
    $certificateHash = [Convert]::ToBase64String($certificate.GetCertHash());

    $manifest = @{
      customKeyIdentifier = $certificateHash
      keyId               = ((New-Guid).ToString())
      type                = "AsymmetricX509Cert"
      usage               = "Verify"
      value               = $certificateBase64
    }

    Write-Host -ForegroundColor Yellow -Object "If neccessary, certificate can be exported as pfx by running following command:"
    Write-Host -ForegroundColor Yellow -Object "`t`t`$certificatePassword = Read-Host -Prompt `"Enter pfx password`" -AsSecureString;"
    Write-Host -ForegroundColor Yellow -Object "`t`tExport-PfxCertificate -Cert `"Cert:\LocalMachine\My\$certificateThumbprint`" -FilePath `"C:\Temp\cert.pfx`" -Password `$certificatePassword;"
    Write-Host;
    Write-Host;

    ConvertTo-Json -InputObject $manifest;
  }

  End
  {

  }
}

New-MicrosoftGraphCertificate -Name "MicrosoftGraphAccess"

```

Once manifest generated, update credentials on Azure and your application is all set:

[[https://raw.githubusercontent.com/wiki/ivfranji/GraphManagedApi/Images/AppCredentials1.png|alt=octocat]]