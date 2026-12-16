# ResellPricing

## Overview

### Available Operations

* [List](#list) - List pricing segments
* [Create](#create) - Create pricing segment
* [Get](#get) - Get pricing segment
* [Update](#update) - Update pricing segment
* [Delete](#delete) - Delete pricing segment
* [ListSegmentRates](#listsegmentrates) - List segment pricing rates
* [UpdateSegmentRate](#updatesegmentrate) - Update segment pricing rate
* [DeleteSegmentRate](#deletesegmentrate) - Reset segment pricing rate
* [ListSegmentClients](#listsegmentclients) - List segment clients
* [ListRates](#listrates) - List pricing rates
* [UpdateRate](#updaterate) - Update base pricing rate
* [DeleteRate](#deleterate) - Reset base pricing rate
* [ListClients](#listclients) - List partner clients
* [ListClientRates](#listclientrates) - List client pricing rates
* [GetClient](#getclient) - Get partner client
* [UpdateClientSegment](#updateclientsegment) - Update client segment association

## List

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Retrieve a paginated list of all pricing segments configured for your organization.

### Example Usage

<!-- UsageSnippet language="csharp" operationID="list-pricing-segments" method="get" path="/v2/connect/pricing-segments" example="list-pricing-segments-200-1" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;

var sdk = new Client(security: new Security() {
    AdvancedAccessToken = "<YOUR_BEARER_TOKEN_HERE>",
});

ListPricingSegmentsRequest req = new ListPricingSegmentsRequest() {
    Limit = 50,
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
};

ListPricingSegmentsResponse? res = await sdk.ResellPricing.ListAsync(req);

while(res != null)
{
    // handle items

    res = await res.Next!();
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [ListPricingSegmentsRequest](../../Models/Requests/ListPricingSegmentsRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[ListPricingSegmentsResponse](../../Models/Requests/ListPricingSegmentsResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 401, 429                           | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |

## Create

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Creates a new pricing segment for your organization, so you can assign clients to it and override your base
rates for them.

### Example Usage

<!-- UsageSnippet language="csharp" operationID="create-pricing-segment" method="post" path="/v2/connect/pricing-segments" example="create-pricing-segment-201-1" -->
```csharp
using Mollie;
using Mollie.Models.Components;

var sdk = new Client(security: new Security() {
    AdvancedAccessToken = "<YOUR_BEARER_TOKEN_HERE>",
});

var res = await sdk.ResellPricing.CreateAsync(
    segmentRequest: new SegmentRequest() {
        Name = "Amsterdam Bars",
    },
    idempotencyKey: "123e4567-e89b-12d3-a456-426",
    xClientSignature: "MEUCIQDx8sJvK3z...",
    xClientSignedAt: "2025-01-01T12:00:00Z"
);

// handle response
```

### Parameters

| Parameter                                                                                                                                                                               | Type                                                                                                                                                                                    | Required                                                                                                                                                                                | Description                                                                                                                                                                             | Example                                                                                                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SegmentRequest`                                                                                                                                                                        | [SegmentRequest](../../Models/Components/SegmentRequest.md)                                                                                                                             | :heavy_check_mark:                                                                                                                                                                      | N/A                                                                                                                                                                                     |                                                                                                                                                                                         |
| `IdempotencyKey`                                                                                                                                                                        | *string*                                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                                      | A unique key to ensure idempotent requests. This key should be a UUID v4 string.                                                                                                        | 123e4567-e89b-12d3-a456-426                                                                                                                                                             |
| `XClientSignature`                                                                                                                                                                      | *string*                                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                                      | A cryptographic signature of the request, used to verify that it was sent by you and hasn't been tampered with. Required if you've enabled request signing for your integration.        | MEUCIQDx8sJvK3z...                                                                                                                                                                      |
| `XClientSignedAt`                                                                                                                                                                       | *string*                                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                                      | The timestamp, in ISO 8601 format, at which you generated the `X-Client-Signature`. Required together with `X-Client-Signature` if you've enabled request signing for your integration. | 2025-01-01T12:00:00Z                                                                                                                                                                    |

### Response

**[CreatePricingSegmentResponse](../../Models/Requests/CreatePricingSegmentResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 400, 401, 422, 429                 | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |

## Get

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Retrieve a single pricing segment by its ID.

### Example Usage

<!-- UsageSnippet language="csharp" operationID="get-pricing-segment" method="get" path="/v2/connect/pricing-segments/{pricingSegmentId}" example="get-pricing-segment-200-1" -->
```csharp
using Mollie;
using Mollie.Models.Components;

var sdk = new Client(security: new Security() {
    AdvancedAccessToken = "<YOUR_BEARER_TOKEN_HERE>",
});

var res = await sdk.ResellPricing.GetAsync(
    pricingSegmentId: "rpst_y27tcqhafthxeHYn5g9AH",
    idempotencyKey: "123e4567-e89b-12d3-a456-426",
    xClientSignature: "MEUCIQDx8sJvK3z...",
    xClientSignedAt: "2025-01-01T12:00:00Z"
);

// handle response
```

### Parameters

| Parameter                                                                                                                                                                               | Type                                                                                                                                                                                    | Required                                                                                                                                                                                | Description                                                                                                                                                                             | Example                                                                                                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `PricingSegmentId`                                                                                                                                                                      | *string*                                                                                                                                                                                | :heavy_check_mark:                                                                                                                                                                      | Provide the ID of the pricing segment.                                                                                                                                                  | rpst_y27tcqhafthxeHYn5g9AH                                                                                                                                                              |
| `IdempotencyKey`                                                                                                                                                                        | *string*                                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                                      | A unique key to ensure idempotent requests. This key should be a UUID v4 string.                                                                                                        | 123e4567-e89b-12d3-a456-426                                                                                                                                                             |
| `XClientSignature`                                                                                                                                                                      | *string*                                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                                      | A cryptographic signature of the request, used to verify that it was sent by you and hasn't been tampered with. Required if you've enabled request signing for your integration.        | MEUCIQDx8sJvK3z...                                                                                                                                                                      |
| `XClientSignedAt`                                                                                                                                                                       | *string*                                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                                      | The timestamp, in ISO 8601 format, at which you generated the `X-Client-Signature`. Required together with `X-Client-Signature` if you've enabled request signing for your integration. | 2025-01-01T12:00:00Z                                                                                                                                                                    |

### Response

**[GetPricingSegmentResponse](../../Models/Requests/GetPricingSegmentResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 401, 404, 429                      | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |

## Update

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Rename an existing pricing segment.

### Example Usage

<!-- UsageSnippet language="csharp" operationID="update-pricing-segment" method="patch" path="/v2/connect/pricing-segments/{pricingSegmentId}" example="update-pricing-segment-200-1" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;

var sdk = new Client(security: new Security() {
    AdvancedAccessToken = "<YOUR_BEARER_TOKEN_HERE>",
});

UpdatePricingSegmentRequest req = new UpdatePricingSegmentRequest() {
    PricingSegmentId = "rpst_y27tcqhafthxeHYn5g9AH",
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
    SegmentRequest = new SegmentRequest() {
        Name = "Amsterdam Bars",
    },
};

var res = await sdk.ResellPricing.UpdateAsync(req);

// handle response
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [UpdatePricingSegmentRequest](../../Models/Requests/UpdatePricingSegmentRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[UpdatePricingSegmentResponse](../../Models/Requests/UpdatePricingSegmentResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 401, 404, 422, 429                 | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |

## Delete

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Permanently delete a pricing segment. Clients assigned to this segment revert to your organization's base
rates.

### Example Usage

<!-- UsageSnippet language="csharp" operationID="delete-pricing-segment" method="delete" path="/v2/connect/pricing-segments/{pricingSegmentId}" -->
```csharp
using Mollie;
using Mollie.Models.Components;

var sdk = new Client(security: new Security() {
    AdvancedAccessToken = "<YOUR_BEARER_TOKEN_HERE>",
});

var res = await sdk.ResellPricing.DeleteAsync(
    pricingSegmentId: "rpst_y27tcqhafthxeHYn5g9AH",
    idempotencyKey: "123e4567-e89b-12d3-a456-426",
    xClientSignature: "MEUCIQDx8sJvK3z...",
    xClientSignedAt: "2025-01-01T12:00:00Z"
);

// handle response
```

### Parameters

| Parameter                                                                                                                                                                               | Type                                                                                                                                                                                    | Required                                                                                                                                                                                | Description                                                                                                                                                                             | Example                                                                                                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `PricingSegmentId`                                                                                                                                                                      | *string*                                                                                                                                                                                | :heavy_check_mark:                                                                                                                                                                      | Provide the ID of the pricing segment.                                                                                                                                                  | rpst_y27tcqhafthxeHYn5g9AH                                                                                                                                                              |
| `IdempotencyKey`                                                                                                                                                                        | *string*                                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                                      | A unique key to ensure idempotent requests. This key should be a UUID v4 string.                                                                                                        | 123e4567-e89b-12d3-a456-426                                                                                                                                                             |
| `XClientSignature`                                                                                                                                                                      | *string*                                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                                      | A cryptographic signature of the request, used to verify that it was sent by you and hasn't been tampered with. Required if you've enabled request signing for your integration.        | MEUCIQDx8sJvK3z...                                                                                                                                                                      |
| `XClientSignedAt`                                                                                                                                                                       | *string*                                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                                      | The timestamp, in ISO 8601 format, at which you generated the `X-Client-Signature`. Required together with `X-Client-Signature` if you've enabled request signing for your integration. | 2025-01-01T12:00:00Z                                                                                                                                                                    |

### Response

**[DeletePricingSegmentResponse](../../Models/Requests/DeletePricingSegmentResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 401, 404, 429                      | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |

## ListSegmentRates

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Retrieve the pricing rates specific to a pricing segment. A product with no rate override here falls back to
your organization's base rate.

### Example Usage

<!-- UsageSnippet language="csharp" operationID="list-segment-pricing-rates" method="get" path="/v2/connect/pricing-segments/{pricingSegmentId}/rates" example="list-segment-pricing-rates-200-1" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;

var sdk = new Client(security: new Security() {
    AdvancedAccessToken = "<YOUR_BEARER_TOKEN_HERE>",
});

ListSegmentPricingRatesRequest req = new ListSegmentPricingRatesRequest() {
    PricingSegmentId = "rpst_y27tcqhafthxeHYn5g9AH",
    Limit = 50,
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
};

ListSegmentPricingRatesResponse? res = await sdk.ResellPricing.ListSegmentRatesAsync(req);

while(res != null)
{
    // handle items

    res = await res.Next!();
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [ListSegmentPricingRatesRequest](../../Models/Requests/ListSegmentPricingRatesRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[ListSegmentPricingRatesResponse](../../Models/Requests/ListSegmentPricingRatesResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 401, 404, 429                      | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |

## UpdateSegmentRate

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Update or create a rate override for a product within this pricing segment.

### Example Usage

<!-- UsageSnippet language="csharp" operationID="update-segment-pricing-rate" method="patch" path="/v2/connect/pricing-segments/{pricingSegmentId}/rates" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;

var sdk = new Client(security: new Security() {
    AdvancedAccessToken = "<YOUR_BEARER_TOKEN_HERE>",
});

UpdateSegmentPricingRateRequest req = new UpdateSegmentPricingRateRequest() {
    PricingSegmentId = "rpst_y27tcqhafthxeHYn5g9AH",
    ProductVariantId = "bvar_F7HzswwWiPa7BdUhzehoH",
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
    UpdatePricingRateRequest = new Mollie.Models.Components.UpdatePricingRateRequest() {
        VariableRate = "2.50",
        FixedRate = new Amount() {
            Currency = "EUR",
            Value = "10.00",
        },
    },
};

var res = await sdk.ResellPricing.UpdateSegmentRateAsync(req);

// handle response
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [UpdateSegmentPricingRateRequest](../../Models/Requests/UpdateSegmentPricingRateRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[UpdateSegmentPricingRateResponse](../../Models/Requests/UpdateSegmentPricingRateResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 401, 403, 404, 422, 429            | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |

## DeleteSegmentRate

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Reset the pricing rate for a product within this segment back to your organization's base rate.

### Example Usage

<!-- UsageSnippet language="csharp" operationID="delete-segment-pricing-rate" method="delete" path="/v2/connect/pricing-segments/{pricingSegmentId}/rates" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;

var sdk = new Client(security: new Security() {
    AdvancedAccessToken = "<YOUR_BEARER_TOKEN_HERE>",
});

DeleteSegmentPricingRateRequest req = new DeleteSegmentPricingRateRequest() {
    PricingSegmentId = "rpst_y27tcqhafthxeHYn5g9AH",
    ProductVariantId = "bvar_F7HzswwWiPa7BdUhzehoH",
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
};

var res = await sdk.ResellPricing.DeleteSegmentRateAsync(req);

// handle response
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [DeleteSegmentPricingRateRequest](../../Models/Requests/DeleteSegmentPricingRateRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[DeleteSegmentPricingRateResponse](../../Models/Requests/DeleteSegmentPricingRateResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 401, 404, 429                      | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |

## ListSegmentClients

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Retrieve a paginated list of clients assigned to this pricing segment.

### Example Usage

<!-- UsageSnippet language="csharp" operationID="list-segment-clients" method="get" path="/v2/connect/pricing-segments/{pricingSegmentId}/clients" example="list-segment-clients-200-1" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;

var sdk = new Client(security: new Security() {
    AdvancedAccessToken = "<YOUR_BEARER_TOKEN_HERE>",
});

ListSegmentClientsRequest req = new ListSegmentClientsRequest() {
    PricingSegmentId = "rpst_y27tcqhafthxeHYn5g9AH",
    Limit = 50,
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
};

ListSegmentClientsResponse? res = await sdk.ResellPricing.ListSegmentClientsAsync(req);

while(res != null)
{
    // handle items

    res = await res.Next!();
}
```

### Parameters

| Parameter                                                                       | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `request`                                                                       | [ListSegmentClientsRequest](../../Models/Requests/ListSegmentClientsRequest.md) | :heavy_check_mark:                                                              | The request object to use for the request.                                      |

### Response

**[ListSegmentClientsResponse](../../Models/Requests/ListSegmentClientsResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 401, 404, 429                      | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |

## ListRates

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Retrieve a paginated list of the pricing rate for every product variant. Each rate is either your own
override or Mollie's default rate, check `source` to tell which. These rates apply to every client that
isn't assigned to a pricing segment overriding them.

### Example Usage

<!-- UsageSnippet language="csharp" operationID="list-pricing-rates" method="get" path="/v2/connect/pricing-rates" example="list-pricing-rates-200-1" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;

var sdk = new Client(security: new Security() {
    AdvancedAccessToken = "<YOUR_BEARER_TOKEN_HERE>",
});

ListPricingRatesRequest req = new ListPricingRatesRequest() {
    Limit = 50,
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
};

ListPricingRatesResponse? res = await sdk.ResellPricing.ListRatesAsync(req);

while(res != null)
{
    // handle items

    res = await res.Next!();
}
```

### Parameters

| Parameter                                                                   | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `request`                                                                   | [ListPricingRatesRequest](../../Models/Requests/ListPricingRatesRequest.md) | :heavy_check_mark:                                                          | The request object to use for the request.                                  |

### Response

**[ListPricingRatesResponse](../../Models/Requests/ListPricingRatesResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 401, 429                           | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |

## UpdateRate

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Update the base pricing rate for a product variant. This rate applies to every client that isn't assigned to
a pricing segment overriding it.

### Example Usage

<!-- UsageSnippet language="csharp" operationID="update-pricing-rate" method="patch" path="/v2/connect/pricing-rates" -->
```csharp
using Mollie;
using Mollie.Models.Components;

var sdk = new Client(security: new Security() {
    AdvancedAccessToken = "<YOUR_BEARER_TOKEN_HERE>",
});

Models.Requests.UpdatePricingRateRequest req = new Mollie.Models.Requests.UpdatePricingRateRequest() {
    ProductVariantId = "bvar_F7HzswwWiPa7BdUhzehoH",
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
    UpdatePricingRateRequestValue = new Mollie.Models.Components.UpdatePricingRateRequest() {
        VariableRate = "2.50",
        FixedRate = new Amount() {
            Currency = "EUR",
            Value = "10.00",
        },
    },
};

var res = await sdk.ResellPricing.UpdateRateAsync(req);

// handle response
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [Models.Requests.UpdatePricingRateRequest](../../Models/Requests/UpdatePricingRateRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[UpdatePricingRateResponse](../../Models/Requests/UpdatePricingRateResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 401, 403, 404, 422, 429            | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |

## DeleteRate

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Reset the base pricing rate for a product variant back to Mollie's default pricing.

### Example Usage

<!-- UsageSnippet language="csharp" operationID="delete-pricing-rate" method="delete" path="/v2/connect/pricing-rates" -->
```csharp
using Mollie;
using Mollie.Models.Components;

var sdk = new Client(security: new Security() {
    AdvancedAccessToken = "<YOUR_BEARER_TOKEN_HERE>",
});

var res = await sdk.ResellPricing.DeleteRateAsync(
    productVariantId: "bvar_F7HzswwWiPa7BdUhzehoH",
    idempotencyKey: "123e4567-e89b-12d3-a456-426",
    xClientSignature: "MEUCIQDx8sJvK3z...",
    xClientSignedAt: "2025-01-01T12:00:00Z"
);

// handle response
```

### Parameters

| Parameter                                                                                                                                                                               | Type                                                                                                                                                                                    | Required                                                                                                                                                                                | Description                                                                                                                                                                             | Example                                                                                                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ProductVariantId`                                                                                                                                                                      | *string*                                                                                                                                                                                | :heavy_check_mark:                                                                                                                                                                      | Provide the ID of the product variant whose pricing rate you want to change.                                                                                                            | bvar_F7HzswwWiPa7BdUhzehoH                                                                                                                                                              |
| `IdempotencyKey`                                                                                                                                                                        | *string*                                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                                      | A unique key to ensure idempotent requests. This key should be a UUID v4 string.                                                                                                        | 123e4567-e89b-12d3-a456-426                                                                                                                                                             |
| `XClientSignature`                                                                                                                                                                      | *string*                                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                                      | A cryptographic signature of the request, used to verify that it was sent by you and hasn't been tampered with. Required if you've enabled request signing for your integration.        | MEUCIQDx8sJvK3z...                                                                                                                                                                      |
| `XClientSignedAt`                                                                                                                                                                       | *string*                                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                                      | The timestamp, in ISO 8601 format, at which you generated the `X-Client-Signature`. Required together with `X-Client-Signature` if you've enabled request signing for your integration. | 2025-01-01T12:00:00Z                                                                                                                                                                    |

### Response

**[DeletePricingRateResponse](../../Models/Requests/DeletePricingRateResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 401, 404, 429                      | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |

## ListClients

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Retrieve a paginated list of your clients, including the pricing segment each one is assigned to. This is the
same list as the [Clients API](list-clients), with pricing segment information embedded.

### Example Usage

<!-- UsageSnippet language="csharp" operationID="list-partner-clients" method="get" path="/v2/connect/clients" example="list-partner-clients-200-1" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;

var sdk = new Client(security: new Security() {
    AdvancedAccessToken = "<YOUR_BEARER_TOKEN_HERE>",
});

ListPartnerClientsRequest req = new ListPartnerClientsRequest() {
    Limit = 50,
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
};

ListPartnerClientsResponse? res = await sdk.ResellPricing.ListClientsAsync(req);

while(res != null)
{
    // handle items

    res = await res.Next!();
}
```

### Parameters

| Parameter                                                                       | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `request`                                                                       | [ListPartnerClientsRequest](../../Models/Requests/ListPartnerClientsRequest.md) | :heavy_check_mark:                                                              | The request object to use for the request.                                      |

### Response

**[ListPartnerClientsResponse](../../Models/Requests/ListPartnerClientsResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 401, 404, 429                      | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |

## ListClientRates

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Retrieve the pricing rates that apply to a client. Check `source` to see whether each rate comes from a
segment, your base rate, or Mollie's default.

### Example Usage

<!-- UsageSnippet language="csharp" operationID="list-client-pricing-rates" method="get" path="/v2/connect/clients/{organizationId}/pricing-rates" example="list-client-pricing-rates-200-1" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;

var sdk = new Client(security: new Security() {
    AdvancedAccessToken = "<YOUR_BEARER_TOKEN_HERE>",
});

ListClientPricingRatesRequest req = new ListClientPricingRatesRequest() {
    OrganizationId = "org_1234567",
    Limit = 50,
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
};

ListClientPricingRatesResponse? res = await sdk.ResellPricing.ListClientRatesAsync(req);

while(res != null)
{
    // handle items

    res = await res.Next!();
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [ListClientPricingRatesRequest](../../Models/Requests/ListClientPricingRatesRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[ListClientPricingRatesResponse](../../Models/Requests/ListClientPricingRatesResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 401, 404, 429                      | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |

## GetClient

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Retrieve a single client by its ID, including the pricing segment it's assigned to. This is the same client
as the [Clients API](get-client), with pricing segment information embedded.

### Example Usage

<!-- UsageSnippet language="csharp" operationID="get-partner-client" method="get" path="/v2/connect/clients/{organizationId}" example="get-partner-client-200-1" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;

var sdk = new Client(security: new Security() {
    AdvancedAccessToken = "<YOUR_BEARER_TOKEN_HERE>",
});

GetPartnerClientRequest req = new GetPartnerClientRequest() {
    OrganizationId = "org_1234567",
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
};

var res = await sdk.ResellPricing.GetClientAsync(req);

// handle response
```

### Parameters

| Parameter                                                                   | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `request`                                                                   | [GetPartnerClientRequest](../../Models/Requests/GetPartnerClientRequest.md) | :heavy_check_mark:                                                          | The request object to use for the request.                                  |

### Response

**[GetPartnerClientResponse](../../Models/Requests/GetPartnerClientResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 401, 404, 429                      | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |

## UpdateClientSegment

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Attach a client to a pricing segment, or pass `null` to detach them from their current segment. An attached
client inherits that segment's pricing rates.

### Example Usage

<!-- UsageSnippet language="csharp" operationID="update-client-segment-association" method="patch" path="/v2/connect/clients/{organizationId}" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;

var sdk = new Client(security: new Security() {
    AdvancedAccessToken = "<YOUR_BEARER_TOKEN_HERE>",
});

UpdateClientSegmentAssociationRequest req = new UpdateClientSegmentAssociationRequest() {
    OrganizationId = "org_1234567",
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
    ClientSegmentAssociationRequest = new ClientSegmentAssociationRequest() {
        PricingSegment = "rpst_y27tcqhafthxeHYn5g9AH",
    },
};

var res = await sdk.ResellPricing.UpdateClientSegmentAsync(req);

// handle response
```

### Parameters

| Parameter                                                                                               | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `request`                                                                                               | [UpdateClientSegmentAssociationRequest](../../Models/Requests/UpdateClientSegmentAssociationRequest.md) | :heavy_check_mark:                                                                                      | The request object to use for the request.                                                              |

### Response

**[UpdateClientSegmentAssociationResponse](../../Models/Requests/UpdateClientSegmentAssociationResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 401, 404, 422, 429                 | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |