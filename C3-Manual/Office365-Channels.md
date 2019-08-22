# Office365 Channels Readme

## Setup

**Note: MWR employees performing C3 tests may skip app registration. Send a slack message to development team, with request for already filled Postman collection.**

Prior to using Office 365 Management APIs within C3, the steps below must be taken.
1. Register an app in Microsoft Azure.
2. Generate secret key for the app.
3. Give the app the correct api permissions.
4. Generate refresh token.
5. Pass token to C3 channel.

#### Register app in Microsoft Azure
Outlook365RestTask and OneDrive365RestFile uses Office 365 Management API to send and receive data.
Each application requesting access to API must be registered with specific API permissions.

Browse to:
```
https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredAppsPreview
```
Click "New registration". You should be presented with the following screen:

![AzureRegister](uploads/0dca01a28f6b4125bc4a6d741e14bafb/AzureRegister.JPG)

Add name for your application.
As supported account types choose "Accounts in any organizational directory and personal Microsoft accounts".
Redirect URI will be used after successful authentication. Setting this URI will make generating authorization code much easier e.g. http://localhost:5555

#### Generate secret key for the app
Under 'Certificates & secrets' generate new secret. Copy the secret as it will be hidden later.

#### Give the app the correct api permissions

Directly after creation of the app, we must now give it the correct permissions. To do this, click on the "API permissions" option.

You should be presented with the following screen:
![AzureApiPermissions](uploads/8e1a28bc560fc3b583a5b40b788458ab/AzureApiPermissions.JPG)

The following permissions are required:
* https://outlook.office365.com/Tasks.Read		(Exchange/Delegated)
* https://outlook.office365.com/Tasks.ReadWrite	(Exchange/Delegated)
* https://graph.microsoft.com/Files.Read		(Graph/Delegated)
* https://graph.microsoft.com/Files.ReadWrite	(Graph/Delegated)

#### Generate refresh tokens.
Create GET request to authorization endpoint. Sign in with account that will be used as a transporting environment (create separate account, do not use work AD). Using internet browser is recommended, during first access, to agree with usage of application popup.

For onedrive channel use:
```
https://login.windows.net/common/oauth2/v2.0/authorize?client_id=<application_id>&response_type=code&scope=offline_access+https://graph.microsoft.com/.default
```

For outlook channel use
```
https://login.windows.net/common/oauth2/v2.0/authorize?client_id=<application_id>&response_type=code&scope=offline_access+https://outlook.office365.com/.default
```

After successful authentication you will be redirected to the URI set during app creation. Copy authorization code returned by endpoint.

Create simple http server, to avoid 404 error code
```C
python -m http.server 5555
```

Create POST request to token endpoint:
```
https://login.windows.net/common/oauth2/v2.0/token
```

Set following fields in request body:
* grant_type=authorization_code
* code=<code_returned_by_auth_endpoint>
* client_id=<application_id>
* client_secret=<secret_generated_in_second_step>

#### Pass token to C3 channel
With created token you should have all the information necessary to use Office 365 Management API in C3.

![CreatingChannel](uploads/93cd457129bca87c7e647c5bf68ca15b/CreatingChannel.jpg)

## Rate Limit

Office Management API introduces rete limit for application. Each channel instance will send GET request every 3 to 6 seconds, to receive packets from server. Multiple channels accessing one office application can consume whole limit causing other connections to throttle.


Both Outlook365RestTask and OneDrive365RestFile are using delay stored in 429 error response header, to wait time period recommended by the server. Refreshed limit will allow some of channels to perform correct transmission, but large amount of instances will consume new limit leaving other instances virtually unusable.


Avoid creating negotiation channels with the same credentials as already working connections that are expensive to lose.
