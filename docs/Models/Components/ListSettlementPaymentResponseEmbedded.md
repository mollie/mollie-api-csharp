# ListSettlementPaymentResponseEmbedded

An object with the embedded resources you requested via the `embed` query string parameter. Only present
in the response of Get payment when the `embed` parameter was used; never present on the responses of
Create, Update, or Cancel payment.


## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `Captures`                                                                                    | List<[EntityCaptureResponse](../../Models/Components/EntityCaptureResponse.md)>               | :heavy_minus_sign:                                                                            | The captures created for this payment. Only present when `embed=captures` is requested.       |
| `Refunds`                                                                                     | List<[EntityRefundResponse](../../Models/Components/EntityRefundResponse.md)>                 | :heavy_minus_sign:                                                                            | The refunds created for this payment. Only present when `embed=refunds` is requested.         |
| `Chargebacks`                                                                                 | List<[EntityChargebackCore](../../Models/Components/EntityChargebackCore.md)>                 | :heavy_minus_sign:                                                                            | The chargebacks created for this payment. Only present when `embed=chargebacks` is requested. |