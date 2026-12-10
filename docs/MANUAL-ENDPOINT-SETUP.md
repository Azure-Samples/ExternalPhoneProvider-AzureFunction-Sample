# Manually create an endpoint for your telephony provider

[Documentation](README.md) | [Script-based deployment](GETTING-STARTED.md) | [Troubleshooting](../setup/docs/Troubleshooting.md)

This article shows you how to create an external phone provider endpoint in your Azure
subscription without running the setup script. Use the Azure portal, Microsoft Entra admin
center, and Microsoft Graph Explorer to deploy the integration, secure it, and configure
evaluation before sending live SMS or voice traffic.

The instructions use a **new, dedicated application**, **Azure Functions Premium (EP1) on
Linux**, and a ready-to-run package. Premium supports manually uploading the package to private
Blob storage and running it through managed identity. It incurs a baseline compute charge.
These are not Flex Consumption deployment instructions.

> [!NOTE]
> For **Choose Your Own Telephony Provider (CYOT)**, the standard customer experience is
> [guided setup in the Microsoft Entra admin center](https://learn.microsoft.com/entra/identity/authentication/choose-your-own-telephony-set-up).
> This article is an alternative for manually building the endpoint infrastructure used by this
> sample. It doesn't purchase a CYOT offer or register an integration in the CYOT setup experience.
> For **Bring Your Own Telephony Provider (BYOT)**, obtain your provider's published integration
> package and configuration first. The same endpoint steps apply when that package follows this
> sample's contract.

In this article, you:

- Register the endpoint application and authorize the Microsoft caller.
- Create the Azure resources and configure managed identities.
- Register an encryption certificate and protect the endpoint with built-in authentication.
- Publish the package, authorize the provider, and evaluate the integration.

## Prerequisites

Before you begin, prepare:

- A Microsoft Entra workforce tenant and an Azure subscription in that tenant, in Azure public cloud.
- A separate test environment, a resource naming convention, and an approved
  [Azure and provider budget](COST-CALCULATOR.md).
- A provider account with the intended channels, countries, sender registrations, and fraud controls.
- A ready-to-run Function ZIP and its checksum from your provider. For the bundled Infobip,
  Soprano, and Telesign adapters, use the sample's
  [language release packages](../TECHNICAL.md#download-a-function-zip).
- A Linux Premium region with sufficient EP1 quota.
- An authorized Microsoft Entra evaluation procedure and controlled test recipients. An ordinary
  Graph Explorer or Azure CLI token isn't the authorized Microsoft phone-provider caller.

### Required permissions

Azure resource roles and Microsoft Entra roles are separate. Activate eligible roles before
starting the corresponding task.

| Task | Required access |
| --- | --- |
| Create resources and Azure role assignments | Subscription Owner, or Contributor plus Role Based Access Control Administrator at the required scopes |
| Register and manage the application and enterprise applications | Permission to register applications and manage the affected application/service principals, such as Application Administrator |
| Grant the Microsoft caller its Microsoft Graph application permission | Privileged Role Administrator |
| Create the Key Vault certificate | Key Vault Certificates Officer on the vault |
| Upload the Function package | Storage Blob Data Contributor on the package container or storage account |
| Read or update the authentication method policy | Authentication Policy Administrator, with the corresponding delegated Graph permission |

Use [Graph Explorer](https://developer.microsoft.com/graph/graph-explorer) for the Microsoft Graph
requests in this article. Sign in to the customer tenant and verify its directory before every
set of changes. In **Modify permissions**, obtain administrator consent for the delegated
permissions needed for the task:

| Graph Explorer task | Delegated permission |
| --- | --- |
| Manage applications, service principals, and federated credentials | `Application.ReadWrite.All` |
| Assign application roles | `AppRoleAssignment.ReadWrite.All` and `Application.Read.All` |
| Read the authentication method policy | `Policy.Read.AuthenticationMethod` |
| Update the authentication method policy | `Policy.ReadWrite.AuthenticationMethod` |

Consent to Graph Explorer permissions doesn't replace your directory role. These delegated
permissions are for the administrator's tool, not permissions to add to the endpoint application.
Review and revoke temporary tooling consent according to your organization's process afterward.

> [!IMPORTANT]
> Tenant restrictions and telephony policy configuration below use Microsoft Graph **beta**.
> Beta APIs can change and aren't supported for production applications. Confirm feature
> availability and the supported administration procedure for your tenant before production use.
> Don't work around an unavailable API by removing the security restriction.

## Step 1: Collect the provider settings

1. Obtain the provider ID, authentication mode, token tenant, API scope, and complete SMS and voice
   URLs from the provider's tested integration instructions.
2. For a bundled adapter, open the matching profile:
   [Infobip](../setup/providers/infobip.json),
   [Soprano](../setup/providers/soprano.json), or
   [Telesign](../setup/providers/telesign.json).
3. Determine the tenant's provider route. Open the following tenant-specific discovery URL in
   your browser, replacing the placeholder with your customer tenant ID:

   ```text
   https://login.microsoftonline.com/<customer-tenant-id>/v2.0/.well-known/openid-configuration
   ```

4. Read `tenant_region_scope`. Use `deployment.routes.eu` when the scope is `EU`; use
   `deployment.routes.global` for other documented scopes. If the property is missing or the
   result is unclear, confirm the route with your administrator or provider before continuing.
   The provider route is separate from the Azure region where you host the Function.
5. Record the values below in a private deployment record.

| Value | Where to find it |
| --- | --- |
| Customer tenant ID | Microsoft Entra admin center > Overview |
| Subscription ID and Azure region | Azure portal > Subscriptions; your approved deployment plan |
| Provider ID | Registered adapter ID, such as `infobip`, `soprano`, or `telesign` |
| Provider discovery tenant | `deployment.tenantId` |
| Provider token tenant | `deployment.AccessTokenScopeTenant`, or `deployment.tenantId` when omitted |
| Provider API application ID and scope | Selected route's `appId` and `scope` |
| SMS and voice URLs | Selected route's `smsEndpoint` and `voiceEndpoint` |
| Additional non-secret settings | `deployment.environmentVariables` and your provider's instructions |

All three bundled providers use OAuth through managed identity federation. If your BYOT package
uses an API key, follow the alternatives called out below and obtain its exact Key Vault secret
names from the provider. Don't invent credentials or use another adapter's settings.

## Step 2: Register the endpoint application

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com).
2. Go to **Entra ID** > **App registrations** > **New registration**.
3. Enter a name, such as **Contoso telephony endpoint**.
4. Select **Accounts in this organizational directory only**. Leave the redirect URI empty and
   select **Register**. OAuth provider tenant access is configured explicitly in step 3.
5. On **Overview**, record the **Application (client) ID**, **Object ID**, and **Directory (tenant) ID**.
6. In Graph Explorer, select **GET** and run:

   ```http
   GET https://graph.microsoft.com/v1.0/applications/<application-object-id>?$select=id,appId,api,appRoles,identifierUris,keyCredentials,tokenEncryptionKeyId
   ```

7. Confirm that this is the new application and save the response. Stop if it already has
   credentials or roles that you haven't reviewed.
8. Select **PATCH** for the application's URL and set access tokens to v2:

   ```http
   PATCH https://graph.microsoft.com/v1.0/applications/<application-object-id>
   ```

   ```json
   {
     "api": {
       "requestedAccessTokenVersion": 2
     },
     "appRoles": [
       {
         "allowedMemberTypes": ["Application"],
         "description": "Allows the Microsoft phone-provider application to invoke this endpoint.",
         "displayName": "Invoke EPP endpoint",
         "id": "ddf32018-9212-41c7-b73c-f5dfe73a2f24",
         "isEnabled": true,
         "value": "Epp.Invoke"
       }
     ]
   }
   ```

9. Expect **204 No Content**, then repeat GET to verify the token version and role.

> [!IMPORTANT]
> This guide consistently uses **v2 access tokens**. Its Easy Auth audience is the endpoint's
> client ID, and its issuer ends in `/v2.0`. Don't combine these values with the v1 issuer and
> identifier-URI audience used by an application left at its default token version.
> Keep `tokenEncryptionKeyId` **null**. Request-payload encryption is configured separately.

Use the **application Object ID** in `/applications/...` URLs. Use the **client ID** for
`appId`, provider authorization, and authentication settings. Service principal Object IDs
in the next steps are different identifiers.

## Step 3: Configure application trust

### Allow the provider tenants for OAuth

For OAuth providers, run the following request in Graph Explorer. Include both the discovery
and token tenants if they differ; include a tenant only once.

```http
PATCH https://graph.microsoft.com/beta/applications/<application-object-id>
```

```json
{
  "signInAudience": "AzureADMultipleOrgs",
  "signInAudienceRestrictions": {
    "@odata.type": "#microsoft.graph.allowedTenantsAudience",
    "kind": "allowedTenants",
    "isHomeTenantAllowed": true,
    "allowedTenantIds": [
      "<provider-discovery-tenant-id>",
      "<provider-token-tenant-id-if-different>"
    ]
  }
}
```

Remove the second entry when the tenant IDs are the same. Read back the configuration:

```http
GET https://graph.microsoft.com/beta/applications/<application-object-id>?$select=id,signInAudience,signInAudienceRestrictions
```

This permits provider-side token exchange while retaining an explicit tenant allowlist.
It doesn't authorize arbitrary applications to call the Function.

For an **API-key BYOT provider**, skip this change and keep the new application single-tenant.
The inbound Microsoft caller grants below are still required.

### Resolve the enterprise applications

1. Use GET to find the endpoint's service principal:

   ```http
   GET https://graph.microsoft.com/v1.0/servicePrincipals?$filter=appId eq '<application-client-id>'&$select=id,appId,appRoleAssignmentRequired
   ```

2. Record its `id` as **endpoint service principal ID**. If the result is empty, create it with
   the following request, then repeat GET:

   ```http
   POST https://graph.microsoft.com/v1.0/servicePrincipals
   ```

   ```json
   {
     "appId": "<application-client-id>"
   }
   ```

3. Require an application-role assignment:

   ```http
   PATCH https://graph.microsoft.com/v1.0/servicePrincipals/<endpoint-service-principal-id>
   ```

   ```json
   {
     "appRoleAssignmentRequired": true
   }
   ```

4. Find the Microsoft phone-provider service principal:

   ```http
   GET https://graph.microsoft.com/v1.0/servicePrincipals?$filter=appId eq '25ec60fa-f18d-41a4-b398-50044c90ce13'&$select=id,appId,displayName
   ```

5. Record its `id` as **Microsoft caller service principal ID**. If absent, use the same
   service principal POST operation with `appId` set to
   `25ec60fa-f18d-41a4-b398-50044c90ce13`. Verify the returned `appId`, not just the display name.
6. Find the Microsoft Graph service principal:

   ```http
   GET https://graph.microsoft.com/v1.0/servicePrincipals?$filter=appId eq '00000003-0000-0000-c000-000000000000'&$select=id,appId,appRoles
   ```

7. Record its `id` as **Graph service principal ID**. In `appRoles`, verify that the enabled
   application role `Application.Read.All` has ID `9a5d68dd-52b0-4cc2-bd40-abcf44ac3a30`.
   If the expected service or role is missing, stop and have your administrator investigate.

### Grant the Microsoft caller access

1. List existing caller assignments before creating either grant:

   ```http
   GET https://graph.microsoft.com/v1.0/servicePrincipals/<microsoft-caller-service-principal-id>/appRoleAssignments
   ```

2. If the corresponding `resourceId` and `appRoleId` pair is absent, grant `Epp.Invoke`:

   ```http
   POST https://graph.microsoft.com/v1.0/servicePrincipals/<microsoft-caller-service-principal-id>/appRoleAssignments
   ```

   ```json
   {
     "principalId": "<microsoft-caller-service-principal-id>",
     "resourceId": "<endpoint-service-principal-id>",
     "appRoleId": "ddf32018-9212-41c7-b73c-f5dfe73a2f24"
   }
   ```

3. With the Privileged Role Administrator role active, use the same POST URL for the Graph grant:

   ```json
   {
     "principalId": "<microsoft-caller-service-principal-id>",
     "resourceId": "<graph-service-principal-id>",
     "appRoleId": "9a5d68dd-52b0-4cc2-bd40-abcf44ac3a30"
   }
   ```

4. Expect **201 Created** for each new assignment. Repeat GET and verify both grants and the
   endpoint's `appRoleAssignmentRequired: true`. Follow `@odata.nextLink` when results are paged.

> [!WARNING]
> The Graph `Application.Read.All` application permission lets the **Microsoft caller** read
> applications and enterprise applications across your tenant, including the public encryption
> certificate. Obtain approval for this tenant-wide access. Don't grant it to the endpoint app
> or a managed identity instead.

## Step 4: Create the Azure resources

1. Sign in to the [Azure portal](https://portal.azure.com) and verify your directory and subscription.
2. Create a dedicated **Resource group**, such as `contoso-telephony-test-rg`, in your approved region.
3. Create a **Storage account** in that group. Use **StorageV2**, **Standard LRS**, secure transfer,
   minimum TLS **1.2**, and disabled anonymous Blob access.
4. Create a **Log Analytics workspace**, then a workspace-based **Application Insights** resource
   linked to that workspace. Record its connection string.
5. Create a **Key vault** with the **Azure role-based access control** permission model, soft delete,
   and purge protection enabled. Assign the certificate operator **Key Vault Certificates Officer**.
6. For an OAuth provider, create a **User Assigned Managed Identity**, such as
   `contoso-telephony-outbound`. Record both its **Client ID** and **Principal ID**.
7. Create a **Function App** with these values:

   | Setting | Value |
   | --- | --- |
   | Hosting option | Functions Premium |
   | Operating system | Linux |
   | Plan size | EP1 |
   | Runtime | Node.js 22, .NET 10 isolated, or Python 3.11, matching the package |
   | Storage | The storage account created above |
   | Monitoring | The Application Insights resource created above |
   | Networking | Disable public access while configuring the endpoint |

8. If the creation experience doesn't expose public access, leave the app empty, open
   **Networking** immediately after creation, and disable public access before publishing code.
9. Open **Settings** > **Identity**. Enable **System assigned**, save, and record its Object
   (principal) ID. Under **User assigned**, add the outbound identity for OAuth providers.
10. Record the app's actual **Default domain** from **Overview**. Don't construct it from the app
    name: Azure can add a unique hostname suffix.
11. Under the app's configuration settings, require **HTTPS Only**, minimum TLS **1.2**, and
    disable FTP and SCM basic-auth publishing credentials. Keep a minimum of one Premium instance
    and review the plan's scale-out limit and costs.

This guide uses a private Blob package instead of Azure Files content storage. In step 9, remove
the portal-created Azure Files settings when switching to that package. See
[Create an app without Azure Files](https://learn.microsoft.com/azure/azure-functions/storage-considerations#create-an-app-without-azure-files)
for the associated performance tradeoffs.

### Assign resource permissions

For each resource, open **Access control (IAM)** > **Add role assignment**, choose the role,
and select the Function App's **system-assigned managed identity** as the member.

| Resource scope | Role for the Function's system-assigned identity |
| --- | --- |
| Host/package storage account | Storage Blob Data Owner |
| Host storage account | Storage Queue Data Contributor |
| Host storage account | Storage Table Data Contributor |
| Key vault | Key Vault Secrets User |
| Application Insights | Monitoring Metrics Publisher |

These storage roles match this sample's infrastructure and cover host storage and private
package access. The outbound user-assigned identity is for provider federation, not these grants.
Assign the package operator **Storage Blob Data Contributor** separately.

Allow time for role propagation. Ensure the Function can reach storage, Key Vault, Microsoft Entra
token endpoints, and the provider URLs. A role assignment doesn't bypass resource firewalls.
Don't enable private endpoints or deny those network paths without configuring connectivity and DNS.

## Step 5: Create the encryption certificate

1. Open the vault > **Certificates** > **Generate/Import**.
2. Select **Generate**, enter a name such as `epp-encryption`, and choose **Self-signed**.
3. Set the subject to `CN=ExternalPhoneProvider` and validity to **12 months**.
4. Configure the certificate policy as follows, using **Advanced Policy Configuration** where needed:

   | Setting | Value |
   | --- | --- |
   | Content type | PEM (`application/x-pem-file`) |
   | Key type and size | RSA, 2048 bits |
   | Exportable private key | Yes |
   | Reuse key on renewal | Yes |
   | Key usage | Key encipherment and data encipherment |
   | Lifetime action | Email contacts 30 days before expiry; not automatic renewal |

5. Create the certificate and wait for an enabled, completed version.
6. Open that version and record the certificate identifier, thumbprint, validity dates, and
   **Secret Identifier**. Use the actual versioned secret identifier; don't replace
   `/certificates/` with `/secrets/` or assume that their version IDs match.
7. Select **Download in CER format** to download only the public certificate.
8. On Windows, open the downloaded certificate > **Details** > **Copy to File**, and export
   **Base-64 encoded X.509 (.CER)**. Open that public file in a text editor. Copy its base64
   certificate content as one line, without the `BEGIN CERTIFICATE` and `END CERTIFICATE` lines.
   Don't export or copy the private-key PEM.

The private key must be exportable because Key Vault supplies its PEM bundle directly to the
Function through a secret reference. This self-signed certificate is for JWE payload encryption,
not the Function's HTTPS certificate.

### Register the public certificate for payload encryption

1. In Graph Explorer, read the application's current credentials:

   ```http
   GET https://graph.microsoft.com/v1.0/applications/<application-object-id>?$select=id,keyCredentials,tokenEncryptionKeyId
   ```

2. For the new application with no existing credentials, run:

   ```http
   PATCH https://graph.microsoft.com/v1.0/applications/<application-object-id>
   ```

   ```json
   {
     "keyCredentials": [
       {
         "type": "AsymmetricX509Cert",
         "usage": "Encrypt",
         "displayName": "CN=ExternalPhoneProvider",
         "startDateTime": "<certificate-not-before-in-UTC>",
         "endDateTime": "<certificate-not-after-in-UTC>",
         "key": "<single-line-base64-public-certificate>"
       }
     ]
   }
   ```

3. Replace the date placeholders with the certificate's actual UTC validity dates in ISO 8601
   format, such as `2026-12-03T19:00:00Z`. Don't copy the illustrative date.
4. Expect **204 No Content**, then repeat GET. Record the returned credential **`keyId`** as
   **encryption key ID**. It is not the certificate thumbprint or Key Vault key identifier.
5. Confirm `usage: Encrypt`, matching public certificate material and validity, and
   `tokenEncryptionKeyId: null`.

> [!WARNING]
> PATCH replaces the `keyCredentials` collection. Don't use the example on an existing
> application without preserving its reviewed credentials. Uploading a certificate through
> **Certificates & secrets** normally creates a signing credential (`Verify`), not this
> payload-encryption credential (`Encrypt`). Don't enable enterprise-application token encryption.

## Step 6: Configure outbound provider authentication

For an **OAuth provider**:

1. Open the endpoint's **App registration** > **Certificates & secrets** >
   **Federated credentials** > **Add credential**.
2. Choose **Other issuer** and enter:

   | Field | Value |
   | --- | --- |
   | Issuer | `https://login.microsoftonline.com/<customer-tenant-id>/v2.0` |
   | Subject identifier | Outbound user-assigned identity's **Principal ID** |
   | Audience | `api://AzureADTokenExchange` |
   | Name | A unique name, such as `telephony-outbound` |

3. Save and read back the credential. Use the identity's **Principal ID** as the subject,
   not its Client ID or the Function's system-assigned Principal ID.
4. Send the provider your customer tenant ID, endpoint application client ID, provider API
   application ID, token tenant, scope, and intended channels through its approved onboarding channel.
5. Have the provider authorize the application, complete any provider-side consent or application-role
   assignment, and link it to your provider account. A customer-side federated credential alone
   doesn't authorize access to the provider.

For an **API-key BYOT provider**, don't create this federation or an outbound OAuth identity.
Have an operator with **Key Vault Secrets Officer** create enabled secret versions with the
exact names required by the adapter. Store the real credentials in Key Vault, not app settings
or Graph Explorer. Follow the package's additional credential configuration instructions.

## Step 7: Register the endpoint identifier URI

1. Using the Function's actual default domain, construct:

   ```text
   api://<function-default-domain>/<application-client-id>
   ```

2. In Graph Explorer, PATCH the new application:

   ```http
   PATCH https://graph.microsoft.com/v1.0/applications/<application-object-id>
   ```

   ```json
   {
     "identifierUris": [
       "api://<function-default-domain>/<application-client-id>"
     ]
   }
   ```

3. Read back `identifierUris`. If tenant application-management policy rejects the URI, stop
   and have your administrator approve the intended configuration; don't silently change
   identity or audience values.

This URI follows the sample's endpoint convention. The v2 token audience remains the
**application client ID**.

## Step 8: Protect the Function with built-in authentication

Keep public access disabled until the authentication configuration has been saved and read back.
The sample's HTTP trigger relies on **App Service Authentication (Easy Auth)** for token
validation; a Function key isn't a replacement.

1. Open the Function App > **Settings** > **Authentication** > **Add identity provider**.
2. Choose **Microsoft**, the workforce tenant configuration, and the **existing endpoint app
   registration**. Don't create a second app registration.
3. Use these settings:

   | Setting | Required value |
   | --- | --- |
   | Application (client) ID | Endpoint application client ID |
   | Issuer URL | `https://login.microsoftonline.com/<customer-tenant-id>/v2.0` |
   | Allowed token audience | Endpoint application client ID |
   | Client application requirement | Allow requests from specific client applications |
   | Allowed client application | `25ec60fa-f18d-41a4-b398-50044c90ce13` |
   | Tenant requirement | Customer tenant only |
   | Restrict access | Require authentication |
   | Unauthenticated requests | HTTP 401 Unauthorized |
   | Token store | Disabled |

4. Save the provider and authentication settings. This is a bearer-token API; no interactive
   user sign-in, client secret, or delegated API scope is required by this sample.
5. Open [Azure Resource Explorer](https://resources.azure.com) and navigate to your subscription >
   resource group > **Microsoft.Web** > **sites** > your Function App > **config** >
   **authsettingsV2**. Use **Read/Write**, **Edit**, and **PUT** only if a required setting
   isn't exposed by the portal. Preserve unrelated resource fields.
6. GET and verify that the effective `properties` include the following values:

   ```json
   {
     "platform": {
       "enabled": true
     },
     "globalValidation": {
       "requireAuthentication": true,
       "unauthenticatedClientAction": "Return401",
       "excludedPaths": []
     },
     "httpSettings": {
       "requireHttps": true
     },
     "identityProviders": {
       "azureActiveDirectory": {
         "enabled": true,
         "registration": {
           "clientId": "<application-client-id>",
           "openIdIssuer": "https://login.microsoftonline.com/<customer-tenant-id>/v2.0"
         },
         "validation": {
           "allowedAudiences": ["<application-client-id>"],
           "defaultAuthorizationPolicy": {
             "allowedApplications": ["25ec60fa-f18d-41a4-b398-50044c90ce13"]
           }
         }
       }
     },
     "login": {
       "tokenStore": {
         "enabled": false
       }
     }
   }
   ```

The resource's REST address is:

```text
https://management.azure.com/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.Web/sites/<function-app-name>/config/authsettingsV2?api-version=2024-04-01
```

The JSON above is the **properties object**, not an entire resource PUT body. Never add
`/api/SendOtp` to excluded paths, allow all client applications, or use `common` or
`organizations` as the trusted issuer.

## Step 9: Upload the package and configure app settings

1. Download `released-package.zip` and `SHA256SUMS.txt` from the same trusted language release.
   Verify the ZIP's SHA-256 using your approved checksum tool before uploading. For example,
   this standalone PowerShell command computes the local hash without running a deployment script:

   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath .\released-package.zip
   ```

2. Inspect the archive. `host.json` must be at its root, and the package must include the
   production dependencies for the selected runtime. Don't deploy the repository source ZIP.
3. In the storage account > **Containers**, create a container named `packages` with
   **Private (no anonymous access)**.
4. Using Microsoft Entra authorization in the storage browser, upload the verified ZIP with a
   version-specific name, such as `epp-javascript-v1.zip`. Record the blob URL without a SAS token.
5. In the Function App > **Settings** > **Environment variables** > **App settings**, enter:

   | Name | Value |
   | --- | --- |
   | `FUNCTIONS_EXTENSION_VERSION` | `~4` |
   | `FUNCTIONS_WORKER_RUNTIME` | `node`, `dotnet-isolated`, or `python`, matching the package |
   | `AzureWebJobsStorage__accountName` | Host storage account name |
   | `AzureWebJobsStorage__credential` | `managedidentity` |
   | `WEBSITE_RUN_FROM_PACKAGE` | Private package blob URL |
   | `WEBSITE_RUN_FROM_PACKAGE_BLOB_MI_RESOURCE_ID` | `SystemAssigned` |
   | `SCM_DO_BUILD_DURING_DEPLOYMENT` | `false` |
   | `ENABLE_ORYX_BUILD` | `false` |
   | `APPLICATIONINSIGHTS_CONNECTION_STRING` | Application Insights connection string |
   | `APPLICATIONINSIGHTS_AUTHENTICATION_STRING` | `Authorization=AAD` |
   | `KEY_VAULT_URL` | `https://<vault-name>.vault.azure.net/` |
   | `EPP_PROVIDER_NAME` | Provider's registered adapter ID |
   | `EPP_PROVIDER_AUTH_MODE` | `oauth`, or `apiKey` for a compatible provider-owned adapter |
   | `EPP_PROVIDER_SMS_ENDPOINT` | Complete approved SMS URL |
   | `EPP_PROVIDER_VOICE_ENDPOINT` | Complete approved voice URL |
   | `EPP_PROVIDER_TIMEOUT_MS` | Selected route's `timeoutMilliseconds`, normally `1500`; maximum `2500` |
   | `EPP_ENCRYPTION_KEY_ID` | Graph encryption credential's `keyId` from step 5 |
   | `EPP_DECRYPTION_KEY_PEM` | `@Microsoft.KeyVault(SecretUri=<exact-versioned-certificate-secret-identifier>)` |
   | `EPP_EXPECTED_AUDIENCE` | Application client ID |
   | `EPP_EXPECTED_ISSUER` | `https://login.microsoftonline.com/<customer-tenant-id>/v2.0` |
   | `EPP_EXPECTED_CLIENT_ID` | `25ec60fa-f18d-41a4-b398-50044c90ce13` |
   | `EPP_TENANT_ID` | Customer tenant ID |

6. For OAuth providers, add:

   | Name | Value |
   | --- | --- |
   | `EPP_PROVIDER_TENANT_ID` | Provider token tenant from step 1 |
   | `EPP_PROVIDER_APP_ID` | Selected route's provider API application ID |
   | `EPP_PROVIDER_SCOPE` | Selected route's exact scope, including `/.default` |
   | `EPP_OUTBOUND_CLIENT_ID` | Endpoint application client ID |
   | `EPP_OUTBOUND_MI_CLIENT_ID` | Outbound user-assigned identity's **Client ID** |

7. Add the provider's additional non-secret settings. For Infobip voice, set
   `INFOBIP_VOICE_SENDER_ID` to your provider-approved caller ID.
8. Remove an existing single-value `AzureWebJobsStorage` connection string, which takes precedence
   over the identity-based settings. Remove any `AzureWebJobsStorage__clientId` or
   `AzureWebJobsStorage__managedIdentityResourceId` left by the wizard so host storage uses the
   system-assigned identity.
9. For this new Linux external-package deployment, remove
   `WEBSITE_CONTENTAZUREFILECONNECTIONSTRING` and `WEBSITE_CONTENTSHARE` if the portal created
   them. Don't set `WEBSITE_RUN_FROM_PACKAGE` to `1`; this procedure uses the private blob URL.
10. Apply the changes and restart the app. In the decryption setting's Key Vault reference
    details, confirm **Resolved** and the intended secret version. Keep Key Vault reference
    resolution on the **system-assigned identity**, the default for a new app.
11. After confirming that no remaining configuration depends on storage account keys, disable
    **Allow storage account key access** on the storage account. Configure Application Insights
    to disable local authentication after confirming its managed-identity ingestion settings.
12. Read back Easy Auth as described in step 8. Only after every required authentication setting
    matches, enable public access under **Networking** for trigger synchronization and validation.
    The deployed code must remain protected by Easy Auth.
13. Manually synchronize triggers. Open
    [Sync Function Triggers](https://learn.microsoft.com/rest/api/appservice/web-apps/sync-function-triggers?view=rest-appservice-2024-04-01),
    select **Try it**, sign in to the customer directory, enter your subscription ID, resource
    group, and Function App name, and run POST. Expect **204 No Content**. Alternatively, use the
    **syncfunctiontriggers** POST action for the app in Azure Resource Explorer. The REST address is:

    ```text
    https://management.azure.com/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.Web/sites/<function-app-name>/syncfunctiontriggers?api-version=2024-04-01
    ```

14. In the Function App's Functions list, verify that **SendOtp** is registered and the host
    starts without package, storage, or Key Vault errors. If not, disable public access and
    resolve the errors before proceeding.

> [!IMPORTANT]
> A Key Vault certificate URL isn't a secret reference. The reference must contain
> `/secrets/<name>/<version>` and resolve to the PEM certificate bundle with its private key.
> Don't paste private-key content into app settings.

The `EPP_EXPECTED_*` settings record the intended inbound trust. They don't replace the
effective Easy Auth configuration or its caller restrictions.

For a future package update, upload a new version-specific blob, update the package URL,
restart, and synchronize triggers again. Retain the previous package for rollback.
For **Flex Consumption**, use its supported package deployment process instead; don't copy
these `WEBSITE_RUN_FROM_PACKAGE` settings or assume a direct container upload deploys the app.

## Step 10: Validate the protected endpoint

1. Read back the Easy Auth configuration and confirm all values in step 8.
2. Verify public access is enabled for the protected Function and record the endpoint:

   ```text
   https://<function-default-domain>/api/SendOtp
   ```

3. In an HTTP client without an Authorization header, POST `{}` to that URL. Expect **401**,
   not a redirect or Function response. If the result differs, close public access and fix
   authentication before proceeding.
4. Have your authorized test operator verify invalid-token and unauthorized-caller rejection.
   Don't disable Easy Auth to make a local token work.
5. Run a valid, encrypted evaluation request through the approved Microsoft caller. Expect
   **200** and the matching nonce, without a provider send.
6. After provider authorization is complete, run a controlled live request for each intended
   channel. Confirm provider acceptance and recipient delivery separately.
7. Review [request monitoring](MONITORING.md). Retain safe correlation IDs, UTC times,
   status codes, latency, and delivery outcomes.

Evaluation checks authentication and payload decryption, not provider authorization or delivery.
A live `200` means provider acceptance, not proof that the recipient received the message.
Investigate an uncertain timeout before retrying; the provider might already have accepted it.
Keep tokens, phone numbers, OTPs, nonces, private keys, and raw request/provider bodies out of logs
and support evidence.

## Step 11: Configure evaluation and gradual rollout

For standard CYOT onboarding, follow the
[Microsoft Entra admin-center profile and evaluation procedure](https://learn.microsoft.com/entra/identity/authentication/choose-your-own-telephony-set-up).
Don't assume the API procedure below creates a CYOT provider subscription or profile.

For BYOT API configuration:

1. Sign in to Graph Explorer as the policy administrator and confirm the customer tenant.
2. GET the existing configuration for each channel you plan to configure:

   | Channel | URL |
   | --- | --- |
   | SMS | `https://graph.microsoft.com/beta/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/sms` |
   | Voice | `https://graph.microsoft.com/beta/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/voice` |

3. Save the complete response, including method state, `includeTargets`, provider settings, and
   channel-specific properties. Agree on rollback conditions. If the method isn't already enabled
   and appropriately targeted, configure it separately through the supported tenant procedure.
4. Immediately before updating, GET again and check for concurrent administrator changes.
5. PATCH the SMS URL with the following body, replacing the endpoint URL and client ID:

   ```json
   {
     "@odata.type": "#microsoft.graph.smsAuthenticationMethodConfiguration",
     "telecomProviderSettings": {
       "url": "https://<function-default-domain>/api/SendOtp",
       "appId": "<application-client-id>",
       "isEvaluationModeEnabled": true,
       "migrationPercentage": 1
     }
   }
   ```

6. For voice, use the voice URL and
   `#microsoft.graph.voiceAuthenticationMethodConfiguration`. Configure channels independently.
   The illustrative `1` percent is a sampling percentage, not a stable test-user group.
7. Expect **204 No Content**. GET again and verify all four provider settings and that existing
   state, targeting, and unrelated settings remain unchanged.
8. Generate eligible test authentication traffic and verify evaluation telemetry. During
   evaluation, Microsoft continues message delivery while the sampled endpoint requests validate
   the integration without sending through your provider.
9. After evaluation and controlled provider-delivery tests pass, PATCH the full
   `telecomProviderSettings` object with `isEvaluationModeEnabled: false` and an approved initial
   traffic percentage. Preserve the endpoint URL, application client ID, and existing targets.
10. Read back every change. Increase `migrationPercentage` gradually toward `100` only while
    authentication, provider delivery, and monitoring meet your agreed criteria.

Don't copy an example that enables live delivery at 100 percent as your first evaluation step.
For more detail, see [evaluation and percentage rollout](../setup/docs/README.md#evaluation-and-percentage-rollout).

## Step 12: Prepare for operations and rollback

1. Save a private deployment record containing the tenant, subscription, resource names,
   actual endpoint URL, client and Object IDs, provider route, package release and checksum,
   identities, certificate and secret versions, encryption key ID, and expiration.
2. Configure Function diagnostics to send logs and metrics to the workspace. Create and test
   [alerts and notification routes](MONITORING.md#alerts).
3. Assign owners for provider account access, fraud controls, authentication failures, costs,
   certificate renewal, and rollback.
4. Configure Key Vault certificate contacts and an independent renewal reminder before the
   final 30 days of certificate validity. Renewal is **manual and coordinated**: update the
   registered public encryption certificate, the Function's pinned secret version and key ID,
   then repeat evaluation and live validation. Key Vault renewal alone doesn't update the endpoint.
5. To pause integration routing, PATCH all four provider settings with `migrationPercentage: 0`,
   then read back the policy and verify actual authentication behavior. Don't assume an alternative
   delivery route is available without testing it.
6. For rollback, restore the reviewed previous provider settings using a targeted PATCH, not
   the complete GET response. Verify restored delivery before retiring the new endpoint.
7. Don't delete resources while a policy still points to them. Review shared Microsoft service
   principal grants before removing anything; deleting an Azure resource group doesn't undo
   directory, provider-account, or authentication-policy changes.

## Troubleshoot setup

| Symptom | Check |
| --- | --- |
| Graph returns `403` | Customer tenant, active directory role, and Graph Explorer delegated consent; Azure Owner isn't a directory role |
| Function isn't listed or host won't start | Package root and dependencies, matching Linux runtime, private blob access, storage roles, and trigger synchronization |
| Decryption reference isn't resolved | System-assigned identity, Key Vault Secrets User, vault networking, PEM content type, enabled secret, and exact version |
| Authorized caller receives `401` or `403` | v2 token version, customer-tenant issuer, client-ID audience, caller app allowlist, and `Epp.Invoke` assignment |
| Evaluation succeeds but live send fails | Provider-side authorization, federated subject Principal ID, outbound identity Client ID, token tenant, scope, and channel URLs |
| Provider accepts but recipient gets nothing | Provider delivery diagnostics, sender registration, supported destination, fraud controls, and account limits |

See [Troubleshooting](../setup/docs/Troubleshooting.md) for safe diagnostic evidence and recovery.
Don't weaken authentication or expose storage or private keys to troubleshoot a failure.

## Related content

- [Choose your own telephony provider: overview](https://learn.microsoft.com/entra/identity/authentication/concept-telephony-providers)
- [Set up BYOT by using APIs](https://learn.microsoft.com/entra/identity/authentication/bring-your-own-telephony-set-up)
- [Create a Function App in the Azure portal](https://learn.microsoft.com/azure/azure-functions/functions-create-function-app-portal)
- [Configure App Service Microsoft Entra authentication](https://learn.microsoft.com/azure/app-service/configure-authentication-provider-aad)
- [Run Functions from an external package URL](https://learn.microsoft.com/azure/azure-functions/deployment-zip-push#run-from-an-external-package-url)
- [Microsoft Graph keyCredential reference](https://learn.microsoft.com/graph/api/resources/keycredential?view=graph-rest-1.0)
- [Sample technical reference](../TECHNICAL.md)
