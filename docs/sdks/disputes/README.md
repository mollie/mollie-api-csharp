# Disputes

## Overview

### Available Operations

* [ListForPayment](#listforpayment) - List payment disputes
* [List](#list) - List disputes
* [Get](#get) - Get dispute
* [ListDefenses](#listdefenses) - List defenses
* [CreateDefense](#createdefense) - Create defense
* [CreateResolution](#createresolution) - Create dispute resolution
* [GetDefense](#getdefense) - Get defense

## ListForPayment

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Returns disputes linked to a payment.

### Example Usage

<!-- UsageSnippet language="csharp" operationID="list-payment-disputes" method="get" path="/v2/payments/{paymentId}/disputes" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;

var sdk = new Client(
    testmode: true,
    security: new Security() {
        ApiKey = "<YOUR_BEARER_TOKEN_HERE>",
    }
);

ListPaymentDisputesRequest req = new ListPaymentDisputesRequest() {
    PaymentId = "tr_5B8cwPMGnU",
    From = "dsp_7MgL4wea46qkRcoTZjWEH",
    Limit = 10,
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
};

ListPaymentDisputesResponse? res = await sdk.Disputes.ListForPaymentAsync(req);

while(res != null)
{
    // handle items

    res = await res.Next!();
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [ListPaymentDisputesRequest](../../Models/Requests/ListPaymentDisputesRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[ListPaymentDisputesResponse](../../Models/Requests/ListPaymentDisputesResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 400, 404, 429                      | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |

## List

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Returns disputes for the authenticated merchant. Filter by status or payment ID, or sort by response deadline.
For update-time synchronization, sort by `updatedAt` in ascending order and follow each next link unchanged.
Pages can repeat disputes. This is an at-least-once scan, not an exactly-once change feed.

### Example Usage

<!-- UsageSnippet language="csharp" operationID="list-disputes" method="get" path="/v2/disputes" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;
using System;

var sdk = new Client(
    testmode: false,
    security: new Security() {
        ApiKey = "<YOUR_BEARER_TOKEN_HERE>",
    }
);

ListDisputesRequest req = new ListDisputesRequest() {
    From = "dsp_7MgL4wea46qkRcoTZjWEH",
    Limit = 10,
    Status = DisputeStatus.ResponseRequired,
    PaymentId = "tr_5B8cwPMGnU",
    SortResponseDueBefore = DisputeSortResponseDueBefore.Desc,
    SortUpdatedAt = DisputeSortUpdatedAt.Asc,
    UpdatedSince = System.DateTime.Parse("2026-01-15T10:30:00Z").ToUniversalTime(),
    Cursor = "opaque-cursor-value",
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
};

ListDisputesResponse? res = await sdk.Disputes.ListAsync(req);

while(res != null)
{
    // handle items

    res = await res.Next!();
}
```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `request`                                                           | [ListDisputesRequest](../../Models/Requests/ListDisputesRequest.md) | :heavy_check_mark:                                                  | The request object to use for the request.                          |

### Response

**[ListDisputesResponse](../../Models/Requests/ListDisputesResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 400, 429                           | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |

## Get

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Returns details about a dispute, including its status, reason, amount, related payment, and requested embeds.

### Example Usage: get-dispute-200-1

<!-- UsageSnippet language="csharp" operationID="get-dispute" method="get" path="/v2/disputes/{disputeId}" example="get-dispute-200-1" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;

var sdk = new Client(
    testmode: false,
    security: new Security() {
        ApiKey = "<YOUR_BEARER_TOKEN_HERE>",
    }
);

GetDisputeRequest req = new GetDisputeRequest() {
    DisputeId = "dsp_5B8cwPMGnU",
    Embed = DisputeEmbed.Evidence,
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
};

var res = await sdk.Disputes.GetAsync(req);

// handle response
```
### Example Usage: get-dispute-200-2

<!-- UsageSnippet language="csharp" operationID="get-dispute" method="get" path="/v2/disputes/{disputeId}" example="get-dispute-200-2" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;

var sdk = new Client(
    testmode: true,
    security: new Security() {
        ApiKey = "<YOUR_BEARER_TOKEN_HERE>",
    }
);

GetDisputeRequest req = new GetDisputeRequest() {
    DisputeId = "dsp_5B8cwPMGnU",
    Embed = DisputeEmbed.Evidence,
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
};

var res = await sdk.Disputes.GetAsync(req);

// handle response
```
### Example Usage: get-dispute-200-3

<!-- UsageSnippet language="csharp" operationID="get-dispute" method="get" path="/v2/disputes/{disputeId}" example="get-dispute-200-3" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;

var sdk = new Client(
    testmode: false,
    security: new Security() {
        ApiKey = "<YOUR_BEARER_TOKEN_HERE>",
    }
);

GetDisputeRequest req = new GetDisputeRequest() {
    DisputeId = "dsp_5B8cwPMGnU",
    Embed = DisputeEmbed.Evidence,
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
};

var res = await sdk.Disputes.GetAsync(req);

// handle response
```
### Example Usage: get-dispute-200-4

<!-- UsageSnippet language="csharp" operationID="get-dispute" method="get" path="/v2/disputes/{disputeId}" example="get-dispute-200-4" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;

var sdk = new Client(
    testmode: true,
    security: new Security() {
        ApiKey = "<YOUR_BEARER_TOKEN_HERE>",
    }
);

GetDisputeRequest req = new GetDisputeRequest() {
    DisputeId = "dsp_5B8cwPMGnU",
    Embed = DisputeEmbed.Evidence,
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
};

var res = await sdk.Disputes.GetAsync(req);

// handle response
```
### Example Usage: get-dispute-200-5

<!-- UsageSnippet language="csharp" operationID="get-dispute" method="get" path="/v2/disputes/{disputeId}" example="get-dispute-200-5" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;

var sdk = new Client(
    testmode: true,
    security: new Security() {
        ApiKey = "<YOUR_BEARER_TOKEN_HERE>",
    }
);

GetDisputeRequest req = new GetDisputeRequest() {
    DisputeId = "dsp_5B8cwPMGnU",
    Embed = DisputeEmbed.Evidence,
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
};

var res = await sdk.Disputes.GetAsync(req);

// handle response
```

### Parameters

| Parameter                                                       | Type                                                            | Required                                                        | Description                                                     |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `request`                                                       | [GetDisputeRequest](../../Models/Requests/GetDisputeRequest.md) | :heavy_check_mark:                                              | The request object to use for the request.                      |

### Response

**[GetDisputeResponse](../../Models/Requests/GetDisputeResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 404, 429                           | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |

## ListDefenses

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Returns defenses submitted for a dispute. Each defense contains the merchant's explanation and evidence.

### Example Usage

<!-- UsageSnippet language="csharp" operationID="list-defenses" method="get" path="/v2/disputes/{disputeId}/defenses" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;

var sdk = new Client(
    testmode: false,
    security: new Security() {
        ApiKey = "<YOUR_BEARER_TOKEN_HERE>",
    }
);

ListDefensesRequest req = new ListDefensesRequest() {
    DisputeId = "dsp_5B8cwPMGnU",
    From = "dspd_5B8cwPMGnU6qLbRvo7qEZo",
    Limit = 10,
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
};

ListDefensesResponse? res = await sdk.Disputes.ListDefensesAsync(req);

while(res != null)
{
    // handle items

    res = await res.Next!();
}
```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `request`                                                           | [ListDefensesRequest](../../Models/Requests/ListDefensesRequest.md) | :heavy_check_mark:                                                  | The request object to use for the request.                          |

### Response

**[ListDefensesResponse](../../Models/Requests/ListDefensesResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 400, 404, 429                      | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |

## CreateDefense

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Submits a defense for a dispute. The API stores the defense before it submits the defense to the payment provider
asynchronously. Reuse the same idempotency key when you retry a request.

### Example Usage

<!-- UsageSnippet language="csharp" operationID="create-defense" method="post" path="/v2/disputes/{disputeId}/defenses" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using System.Collections.Generic;

var sdk = new Client(
    testmode: false,
    security: new Security() {
        ApiKey = "<YOUR_BEARER_TOKEN_HERE>",
    }
);

Models.Requests.CreateDefenseRequest req = new Mollie.Models.Requests.CreateDefenseRequest() {
    DisputeId = "dsp_5B8cwPMGnU",
    IdempotencyKey = "123e4567-e89b-12d3-a456-426614174000",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
    CreateDefenseRequestValue = new Mollie.Models.Components.CreateDefenseRequest() {
        Description = "Customer received the product and used it before disputing.",
        Evidence = new List<CreateDefenseRequestEvidence>() {
            new CreateDefenseRequestEvidence() {
                FileId = "file_1A2B3C4D5E",
                Description = "Shipping confirmation",
                Type = EvidenceType.ShippingProof,
            },
        },
    },
};

var res = await sdk.Disputes.CreateDefenseAsync(req);

// handle response
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [Models.Requests.CreateDefenseRequest](../../Models/Requests/CreateDefenseRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[CreateDefenseResponse](../../Models/Requests/CreateDefenseResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 400, 401, 403, 404, 422, 429       | application/hal+json               |
| Mollie.Models.Errors.ErrorResponse | 503                                | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |

## CreateResolution

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Accepting the loss is an available action for a dispute.

Accepting the loss means that you have no evidence to submit and acknowledge the dispute as lost.

The dispute status changes to `lost`. The payment provider may create a chargeback or confirm an existing
chargeback.

The API processes this request synchronously. The action is irreversible.
Reuse the same idempotency key when you retry a request.

### Example Usage

<!-- UsageSnippet language="csharp" operationID="create-dispute-resolution" method="post" path="/v2/disputes/{disputeId}/resolutions" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;

var sdk = new Client(
    testmode: false,
    security: new Security() {
        ApiKey = "<YOUR_BEARER_TOKEN_HERE>",
    }
);

CreateDisputeResolutionRequest req = new CreateDisputeResolutionRequest() {
    DisputeId = "dsp_5B8cwPMGnU",
    IdempotencyKey = "123e4567-e89b-12d3-a456-426614174000",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
    RequestBody = new CreateDisputeResolutionRequestBody() {
        Type = ResolutionType.LossAccepted,
    },
};

var res = await sdk.Disputes.CreateResolutionAsync(req);

// handle response
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [CreateDisputeResolutionRequest](../../Models/Requests/CreateDisputeResolutionRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[CreateDisputeResolutionResponse](../../Models/Requests/CreateDisputeResolutionResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 400, 401, 403, 404, 422, 429       | application/hal+json               |
| Mollie.Models.Errors.ErrorResponse | 503                                | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |

## GetDefense

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Retrieves the details of a specific defense, including all evidence and the merchant's explanation. Useful for
reviewing previously submitted responses to a dispute.

### Example Usage

<!-- UsageSnippet language="csharp" operationID="get-defense" method="get" path="/v2/disputes/{disputeId}/defenses/{defenseId}" -->
```csharp
using Mollie;
using Mollie.Models.Components;
using Mollie.Models.Requests;

var sdk = new Client(
    testmode: false,
    security: new Security() {
        ApiKey = "<YOUR_BEARER_TOKEN_HERE>",
    }
);

GetDefenseRequest req = new GetDefenseRequest() {
    DisputeId = "dsp_5B8cwPMGnU",
    DefenseId = "dspd_5B8cwPMGnU6qLbRvo7qEZo",
    IdempotencyKey = "123e4567-e89b-12d3-a456-426",
    XClientSignature = "MEUCIQDx8sJvK3z...",
    XClientSignedAt = "2025-01-01T12:00:00Z",
};

var res = await sdk.Disputes.GetDefenseAsync(req);

// handle response
```

### Parameters

| Parameter                                                       | Type                                                            | Required                                                        | Description                                                     |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `request`                                                       | [GetDefenseRequest](../../Models/Requests/GetDefenseRequest.md) | :heavy_check_mark:                                              | The request object to use for the request.                      |

### Response

**[GetDefenseResponse](../../Models/Requests/GetDefenseResponse.md)**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Mollie.Models.Errors.ErrorResponse | 404, 429                           | application/hal+json               |
| Mollie.Models.Errors.APIException  | 4XX, 5XX                           | \*/\*                              |