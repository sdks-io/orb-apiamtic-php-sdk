
# Other Sub Line Item

*This model accepts additional fields of type array.*

## Structure

`OtherSubLineItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `amount` | `string` | Required | The total amount for this sub line item. | getAmount(): string | setAmount(string amount): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `quantity` | `float` | Required | - | getQuantity(): float | setQuantity(float quantity): void |
| `grouping` | [`?SubLineItemGrouping`](../../doc/models/sub-line-item-grouping.md) | Required | - | getGrouping(): ?SubLineItemGrouping | setGrouping(?SubLineItemGrouping grouping): void |
| `type` | `string` | Required, Constant | **Value**: `'\'null\''` | getType(): string | setType(string type): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\OtherSubLineItemBuilder;
use ApiReferenceLib\Models\Builders\SubLineItemGroupingBuilder;
use ApiReferenceLib\ApiHelper;

$otherSubLineItem = OtherSubLineItemBuilder::init(
    '9.00',
    'Tier One',
    5
)
    ->grouping(
        SubLineItemGroupingBuilder::init(
            'region'
        )
            ->value('west')
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

