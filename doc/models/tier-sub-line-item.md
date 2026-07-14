
# Tier Sub Line Item

*This model accepts additional fields of type array.*

## Structure

`TierSubLineItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `amount` | `string` | Required | The total amount for this sub line item. | getAmount(): string | setAmount(string amount): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `quantity` | `float` | Required | - | getQuantity(): float | setQuantity(float quantity): void |
| `grouping` | [`?SubLineItemGrouping`](../../doc/models/sub-line-item-grouping.md) | Required | - | getGrouping(): ?SubLineItemGrouping | setGrouping(?SubLineItemGrouping grouping): void |
| `type` | `string` | Required, Constant | **Value**: `'tier'` | getType(): string | setType(string type): void |
| `tierConfig` | [`TierSubLineItemTierConfig`](../../doc/models/tier-sub-line-item-tier-config.md) | Required | - | getTierConfig(): TierSubLineItemTierConfig | setTierConfig(TierSubLineItemTierConfig tierConfig): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\TierSubLineItemBuilder;
use ApiReferenceLib\Models\Builders\TierSubLineItemTierConfigBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\SubLineItemGroupingBuilder;

$tierSubLineItem = TierSubLineItemBuilder::init(
    '9.00',
    'Tier One',
    5,
    TierSubLineItemTierConfigBuilder::init(
        1,
        '3.00'
    )
        ->lastUnit(1000)
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build()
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

