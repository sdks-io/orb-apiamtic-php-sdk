
# Fixed Fee Quantity Change

## Structure

`FixedFeeQuantityChange`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `priceId` | `string` | Required | Price for which the quantity should be updated. Must be a fixed fee. | getPriceId(): string | setPriceId(string priceId): void |
| `quantity` | `float` | Required | - | getQuantity(): float | setQuantity(float quantity): void |
| `effectiveDate` | `?DateTime` | Optional | The date that the quantity change should take effect, localized to the customer's timezone. If this parameter is not passed in, the quantity change is effective according to `change_option`. | getEffectiveDate(): ?\DateTime | setEffectiveDate(?\DateTime effectiveDate): void |
| `changeOption` | [`?string(ChangeOption)`](../../doc/models/change-option.md) | Optional | Determines when the change takes effect. Note that if `effective_date` is specified, this defaults to `effective_date`. Otherwise, this defaults to `immediate` unless it's explicitly set to `upcoming_invoice`.<br><br>**Default**: `ChangeOption::IMMEDIATE` | getChangeOption(): ?string | setChangeOption(?string changeOption): void |
| `allowInvoiceCreditOrVoid` | `?bool` | Optional | If false, this request will fail if it would void an issued invoice or create a credit note. Consider using this as a safety mechanism if you do not expect existing invoices to be changed.<br><br>**Default**: `true` | getAllowInvoiceCreditOrVoid(): ?bool | setAllowInvoiceCreditOrVoid(?bool allowInvoiceCreditOrVoid): void |

## Example

```php
use ApiReferenceLib\Models\Builders\FixedFeeQuantityChangeBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\ChangeOption;

$fixedFeeQuantityChange = FixedFeeQuantityChangeBuilder::init(
    'price_id2',
    108.84
)
    ->effectiveDate(DateTimeHelper::fromSimpleDate('2022-12-21'))
    ->changeOption(ChangeOption::IMMEDIATE)
    ->allowInvoiceCreditOrVoid(true)
    ->build();
```

