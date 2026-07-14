
# Pay Invoice Params

## Structure

`PayInvoiceParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `sharedPaymentTokenId` | `string` | Required | The ID of a shared payment token granted by an agent to use for this payment. | getSharedPaymentTokenId(): string | setSharedPaymentTokenId(string sharedPaymentTokenId): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PayInvoiceParamsBuilder;

$payInvoiceParams = PayInvoiceParamsBuilder::init(
    'shared_payment_token_id8'
)->build();
```

