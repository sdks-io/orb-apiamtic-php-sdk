
# Price Group

*This model accepts additional fields of type array.*

## Structure

`PriceGroup`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `groupingKey` | `string` | Required | Grouping key to break down a single price's costs | getGroupingKey(): string | setGroupingKey(string groupingKey): void |
| `groupingValue` | `?string` | Required | - | getGroupingValue(): ?string | setGroupingValue(?string groupingValue): void |
| `secondaryGroupingKey` | `?string` | Required | If the price is a matrix price, this is the second dimension key | getSecondaryGroupingKey(): ?string | setSecondaryGroupingKey(?string secondaryGroupingKey): void |
| `secondaryGroupingValue` | `?string` | Required | - | getSecondaryGroupingValue(): ?string | setSecondaryGroupingValue(?string secondaryGroupingValue): void |
| `quantity` | `?float` | Optional | The price's quantity for the group | getQuantity(): ?float | setQuantity(?float quantity): void |
| `total` | `string` | Required | Total costs for this group for the timeframe. Note that this does not account for any minimums or discounts. | getTotal(): string | setTotal(string total): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PriceGroupBuilder;
use ApiReferenceLib\ApiHelper;

$priceGroup = PriceGroupBuilder::init(
    'grouping_key4',
    'total2'
)
    ->groupingValue('grouping_value8')
    ->secondaryGroupingKey('secondary_grouping_key8')
    ->secondaryGroupingValue('secondary_grouping_value8')
    ->quantity(184.58)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

