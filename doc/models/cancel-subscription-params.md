
# Cancel Subscription Params

## Structure

`CancelSubscriptionParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `cancelOption` | [`string(CancelOption)`](../../doc/models/cancel-option.md) | Required | Determines the timing of subscription cancellation | getCancelOption(): string | setCancelOption(string cancelOption): void |
| `cancellationDate` | `?DateTime` | Optional | The date that the cancellation should take effect. This parameter can only be passed if the `cancel_option` is `requested_date`. | getCancellationDate(): ?\DateTime | setCancellationDate(?\DateTime cancellationDate): void |
| `allowInvoiceCreditOrVoid` | `?bool` | Optional | If false, this request will fail if it would void an issued invoice or create a credit note. Consider using this as a safety mechanism if you do not expect existing invoices to be changed.<br><br>**Default**: `true` | getAllowInvoiceCreditOrVoid(): ?bool | setAllowInvoiceCreditOrVoid(?bool allowInvoiceCreditOrVoid): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CancelSubscriptionParamsBuilder;
use ApiReferenceLib\Models\CancelOption;
use ApiReferenceLib\Utils\DateTimeHelper;

$cancelSubscriptionParams = CancelSubscriptionParamsBuilder::init(
    CancelOption::REQUESTED_DATE
)
    ->cancellationDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->allowInvoiceCreditOrVoid(true)
    ->build();
```

