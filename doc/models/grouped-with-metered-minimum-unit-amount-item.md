
# Grouped with Metered Minimum Unit Amount Item

Configuration for a unit amount

## Structure

`GroupedWithMeteredMinimumUnitAmountItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `pricingValue` | `string` | Required | - | getPricingValue(): string | setPricingValue(string pricingValue): void |
| `unitAmount` | `string` | Required | Per unit amount | getUnitAmount(): string | setUnitAmount(string unitAmount): void |

## Example

```php
use ApiReferenceLib\Models\Builders\GroupedWithMeteredMinimumUnitAmountItemBuilder;

$groupedWithMeteredMinimumUnitAmountItem = GroupedWithMeteredMinimumUnitAmountItemBuilder::init(
    'pricing_value6',
    'unit_amount2'
)->build();
```

