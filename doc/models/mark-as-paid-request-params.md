
# Mark as Paid Request Params

## Structure

`MarkAsPaidRequestParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `paymentReceivedDate` | `DateTime` | Required | A date string to specify the date of the payment. | getPaymentReceivedDate(): \DateTime | setPaymentReceivedDate(\DateTime paymentReceivedDate): void |
| `externalId` | `?string` | Optional | An optional external ID to associate with the payment. | getExternalId(): ?string | setExternalId(?string externalId): void |
| `notes` | `?string` | Optional | An optional note to associate with the payment. | getNotes(): ?string | setNotes(?string notes): void |

## Example

```php
use ApiReferenceLib\Models\Builders\MarkAsPaidRequestParamsBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;

$markAsPaidRequestParams = MarkAsPaidRequestParamsBuilder::init(
    DateTimeHelper::fromSimpleDateRequired('2023-09-22')
)
    ->externalId('external_payment_id_123')
    ->notes('notes6')
    ->build();
```

