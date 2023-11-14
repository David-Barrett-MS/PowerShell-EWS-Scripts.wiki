# Exchange Online OAuth Configuration

All the EWS scripts in this repository require the EWS Managed API.  This can be downloaded and compiled from the [EWS Managed API Github Repository](https://github.com/OfficeDev/ews-managed-api), or alternatively you can download and use the [compiled binary](https://github.com/David-Barrett-MS/PowerShell-EWS-Scripts/blob/master/Legacy/Microsoft.Exchange.WebServices.dll) I have included in this repository.  Place the EWS API dll in the same folder as the script (that is where it looks first).  If the EWS API is not found in the current folder, the script will search Program Files for it (it is often installed with Office), but this will add a possibly significant start-up delay.

To be able to successfully use any of the scripts in this repository against Exchange Online, you must set up an application registration in your tenant with the relevant access and permissions.  The application information can then be passed to the relevant script using the -OAuth parameters.  The OAuth parameters are common across all the scripts:

`-OAuth`: this switch must be included to enable OAuth for the script.

`-OAuthClientId`: The application Id as registered in Azure AD.

`-OAuthTenantId`: The tenant Id in which the application is registered.  If missing, application is assumed to be multi-tenant and the common log-in URL will be used (note that all scripts may not support this, please confirm in the script docs or code itself).

`-OAuthRedirectUri`: The redirect Uri of the Azure registered application (defaults to http://localhost/code).

`-OAuthSecretKey`: Secret key to be used when obtaining access token (as generated in Azure AD).  If this is specified, then application permissions are requested and no user log-on will be required.  You will also need to use -Impersonate switch with this OAuth flow (as the application uses impersonation to access the mailboxes).

`-OAuthCertificate`: The OAuth certificate to be used when obtaining access token (this flow requires access to the private key of the certificate uploaded to Azure AD).  Application permissions are requested in this scenario.  You can obtain a certificate from your own certificate store using the thumbprint:

``` PowerShell
Get-Item Cert:\CurrentUser\My\50B510B4AE120D9B0EE3F059B6DD494469CD6D3B.
```

The scripts require no external libraries to use OAuth except when using certificate authentication.  In that case, the scripts require [MSAL](https://learn.microsoft.com/en-us/azure/active-directory/develop/msal-overview) (just place the current version of the MSAL library in the same folder as the script if you need to use certificate authentication).

## Configuring the application

The full guidance for registering an application in Azure AD for it to be able to access mailboxes using EWS is documented here: [Register Your Application](https://learn.microsoft.com/en-us/exchange/client-developer/exchange-web-services/how-to-authenticate-an-ews-application-by-using-oauth#register-your-application)

The below guide gives the steps to register an application for use with scripts in this repository using application access with secret key (the steps were taken from the above article, but I've included the specific requirements for the scripts).

### Register your application

1. Open a browser and navigate to the [Azure Active Directory admin center](https://aad.portal.azure.com) and login using an account with appropriate permissions to add an application registration (e.g. tenant administrator).

1. Select **Azure Active Directory** in the left-hand navigation, then select **App registrations** under **Manage**.

1. Select **New registration**. On the **Register an application** page, set the values as follows.

    - Set **Name** to a friendly name for your reference.
    - Set **Supported account types** to the choice that makes sense for your scenario.
    - For **Redirect URI**, change the dropdown to **Public client (mobile & desktop)** and set the value to `http://localhost/code`.

1. Choose **Register**. On the next page, copy the values of the **Application (client) ID** and **Directory (tenant) ID** and save them - these become the values for the `-OAuthClientId` and `-OAuthTenantId` parameters respectively when calling the script.

### Configure application permissions

1. Select **Manifest** in the left-hand navigation under **Manage**.

1. Locate the `requiredResourceAccess` property in the manifest, and add the following inside the square brackets (`[]`):

    ```json
    {
        "resourceAppId": "00000002-0000-0ff1-ce00-000000000000",
        "resourceAccess": [
            {
                "id": "dc890d15-9560-4a4c-9b7f-a736ec74ec40",
                "type": "Role"
            }
        ]
    }
    ```

1. Select **Save**.

1. Select **API permissions** under **Manage**. Confirm that the **full_access_as_app** permission is listed.

1. Select **Grant admin consent for org** and accept the consent dialog.

### Configure secret key

1. Select **Certificates & Secrets** in the left-hand navigation under **Manage**.

1. Select **New client secret**, enter a short description and select **Add**.

1. Copy the **Value** of the newly added client secret and store it securely.  This will be the value that is passed to the `-OAuthSecretKey` parameter when calling a script.

## Calling the script

Once the above steps are completed, you should be able to test the appropriate script.  For example, to use the above details with the Remove-DuplicateItems.ps1 script, you would use the following command from PowerShell:

``` PowerShell
.\Remove-DuplicateItems.ps1 -Mailbox 1@demonmaths.co.uk -Office365 -RecurseFolders -MatchEntireMailbox -OAuth -OAuthClientId f61d7821-7aaf-4d24-b34f-ca50528bcc7b -OAuthTenantId fc69f6a8-90cd-4047-977d-0c768925b8ec -OAuthSecretKey xx -Impersonate -WhatIf
```

There is no need to pass in the `-OAuthRedirectUrl` parameter as we configured the default value for the script when registering the application.