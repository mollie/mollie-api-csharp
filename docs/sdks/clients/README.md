# Clients

## Overview

### Available Operations

* [List](#list) - List clients
* [Get](#get) - Get client
* [GetBillingConfiguration](#getbillingconfiguration) - Get billing configuration
* [UpdateBillingConfiguration](#updatebillingconfiguration) - Update billing configuration

## List

Retrieve a list of all clients linked to your account.

The results are paginated.

### Example Usage

<!-- UsageSnippet language="csharp" operationID="list-clients" method="get" path="/v2/clients" example="list-clients-200-1" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;

var sdk = new Client(security: new Security() {
    AdvancedAccessToken = "<YOUR_BEARER_TOKEN_HERE>",
});

ListClientsRequest req = new ListClientsRequest() {
    Embed = "organization",
    From = "org_12345678",
    Limit = 50,
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
};

ListClientsResponse? res = await sdk.Clients.ListAsync(req);

while(res != null)
{
    // handle items

    res = await res.Next!();
}
```

### Parameters

| Parameter                                                         | Type                                                              | Required                                                          | Description                                                       |
| ----------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- |
| `request`                                                         | [ListClientsRequest](../../Models/Requests/ListClientsRequest.md) | :heavy_check_mark:                                                | The request object to use for the request.                        |

### Response

**[ListClientsResponse](../../Models/Requests/ListClientsResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 400, 404, 429                      | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |

## Get

Retrieve a single client by its ID.

### Example Usage: get-client-200-1

<!-- UsageSnippet language="csharp" operationID="get-client" method="get" path="/v2/clients/{organizationId}" example="get-client-200-1" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;

var sdk = new Client(security: new Security() {
    AdvancedAccessToken = "<YOUR_BEARER_TOKEN_HERE>",
});

GetClientRequest req = new GetClientRequest() {
    OrganizationId = "org_1234567",
    Embed = "organization",
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
};

var res = await sdk.Clients.GetAsync(req);

// handle response
```
### Example Usage: get-client-200-2

<!-- UsageSnippet language="csharp" operationID="get-client" method="get" path="/v2/clients/{organizationId}" example="get-client-200-2" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;

var sdk = new Client(security: new Security() {
    AdvancedAccessToken = "<YOUR_BEARER_TOKEN_HERE>",
});

GetClientRequest req = new GetClientRequest() {
    OrganizationId = "org_1234567",
    Embed = "organization",
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
};

var res = await sdk.Clients.GetAsync(req);

// handle response
```
### Example Usage: get-client-200-3

<!-- UsageSnippet language="csharp" operationID="get-client" method="get" path="/v2/clients/{organizationId}" example="get-client-200-3" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;

var sdk = new Client(security: new Security() {
    AdvancedAccessToken = "<YOUR_BEARER_TOKEN_HERE>",
});

GetClientRequest req = new GetClientRequest() {
    OrganizationId = "org_1234567",
    Embed = "organization",
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
};

var res = await sdk.Clients.GetAsync(req);

// handle response
```
### Example Usage: get-client-200-4

<!-- UsageSnippet language="csharp" operationID="get-client" method="get" path="/v2/clients/{organizationId}" example="get-client-200-4" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;

var sdk = new Client(security: new Security() {
    AdvancedAccessToken = "<YOUR_BEARER_TOKEN_HERE>",
});

GetClientRequest req = new GetClientRequest() {
    OrganizationId = "org_1234567",
    Embed = "organization",
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
};

var res = await sdk.Clients.GetAsync(req);

// handle response
```

### Parameters

| Parameter                                                     | Type                                                          | Required                                                      | Description                                                   |
| ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| `request`                                                     | [GetClientRequest](../../Models/Requests/GetClientRequest.md) | :heavy_check_mark:                                            | The request object to use for the request.                    |

### Response

**[GetClientResponse](../../Models/Requests/GetClientResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 404, 429                           | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |

## GetBillingConfiguration

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change. To
> join the beta program, reach out to [partners@mollie.com](mailto:partners@mollie.com).

Retrieve the billing configuration for a single client.

### Example Usage: get-billing-configuration-200-1

<!-- UsageSnippet language="csharp" operationID="get-billing-configuration" method="get" path="/v2/clients/{organizationId}/billing-configuration" example="get-billing-configuration-200-1" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;
using System.Collections.Generic;

var sdk = new Client(security: new Security() {
    AdvancedAccessToken = "<YOUR_BEARER_TOKEN_HERE>",
});

GetBillingConfigurationRequest req = new GetBillingConfigurationRequest() {
    OrganizationId = "org_1234567",
    Embed = new List<BillingConfigurationEmbed>() {
        BillingConfigurationEmbed.InvoiceTemplate,
    },
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
};

var res = await sdk.Clients.GetBillingConfigurationAsync(req);

// handle response
```
### Example Usage: get-billing-configuration-200-2

<!-- UsageSnippet language="csharp" operationID="get-billing-configuration" method="get" path="/v2/clients/{organizationId}/billing-configuration" example="get-billing-configuration-200-2" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;
using System.Collections.Generic;

var sdk = new Client(security: new Security() {
    AdvancedAccessToken = "<YOUR_BEARER_TOKEN_HERE>",
});

GetBillingConfigurationRequest req = new GetBillingConfigurationRequest() {
    OrganizationId = "org_1234567",
    Embed = new List<BillingConfigurationEmbed>() {
        BillingConfigurationEmbed.InvoiceTemplate,
    },
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
};

var res = await sdk.Clients.GetBillingConfigurationAsync(req);

// handle response
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [GetBillingConfigurationRequest](../../Models/Requests/GetBillingConfigurationRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[GetBillingConfigurationResponse](../../Models/Requests/GetBillingConfigurationResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 403, 404, 429                      | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |

## UpdateBillingConfiguration

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change. To
> join the beta program, reach out to [partners@mollie.com](mailto:partners@mollie.com).

Update a client's billing configuration by attaching or detaching a tax scheme and/or an invoice template.

### Example Usage

<!-- UsageSnippet language="csharp" operationID="update-billing-configuration" method="patch" path="/v2/clients/{organizationId}/billing-configuration" example="update-billing-configuration-400-1" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;

var sdk = new Client(security: new Security() {
    AdvancedAccessToken = "<YOUR_BEARER_TOKEN_HERE>",
});

UpdateBillingConfigurationRequest req = new UpdateBillingConfigurationRequest() {
    OrganizationId = "org_1234567",
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
    RequestUpdateBillingConfiguration = new RequestUpdateBillingConfiguration() {
        TaxSchemeId = "taxs_y27tcqhafthxeHYn5g9BJ",
        InvoiceTemplateId = "invt_y27tcqhafthxeHYn5g9BJ",
    },
};

var res = await sdk.Clients.UpdateBillingConfigurationAsync(req);

// handle response
```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `request`                                                                                       | [UpdateBillingConfigurationRequest](../../Models/Requests/UpdateBillingConfigurationRequest.md) | :heavy_check_mark:                                                                              | The request object to use for the request.                                                      |

### Response

**[UpdateBillingConfigurationResponse](../../Models/Requests/UpdateBillingConfigurationResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 400, 403, 404, 422, 429            | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |