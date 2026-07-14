
# Trigger Subscription Phase Params

## Structure

`TriggerSubscriptionPhaseParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `effectiveDate` | `?DateTime` | Optional | The date on which the phase change should take effect. If not provided, defaults to today in the customer's timezone. | getEffectiveDate(): ?\DateTime | setEffectiveDate(?\DateTime effectiveDate): void |
| `allowInvoiceCreditOrVoid` | `?bool` | Optional | If false, this request will fail if it would void an issued invoice or create a credit note. Consider using this as a safety mechanism if you do not expect existing invoices to be changed.<br><br>**Default**: `true` | getAllowInvoiceCreditOrVoid(): ?bool | setAllowInvoiceCreditOrVoid(?bool allowInvoiceCreditOrVoid): void |

## Example

```php
use ApiReferenceLib\Models\Builders\TriggerSubscriptionPhaseParamsBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;

$triggerSubscriptionPhaseParams = TriggerSubscriptionPhaseParamsBuilder::init()
    ->effectiveDate(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->allowInvoiceCreditOrVoid(true)
    ->build();
```

