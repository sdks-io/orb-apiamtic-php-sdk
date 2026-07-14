
# Matrix Sub Line Item

*This model accepts additional fields of type array.*

## Structure

`MatrixSubLineItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `amount` | `string` | Required | The total amount for this sub line item. | getAmount(): string | setAmount(string amount): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `quantity` | `float` | Required | - | getQuantity(): float | setQuantity(float quantity): void |
| `grouping` | [`?SubLineItemGrouping`](../../doc/models/sub-line-item-grouping.md) | Required | - | getGrouping(): ?SubLineItemGrouping | setGrouping(?SubLineItemGrouping grouping): void |
| `type` | `string` | Required, Constant | **Value**: `'matrix'` | getType(): string | setType(string type): void |
| `scaledQuantity` | `?float` | Optional | The scaled quantity for this line item for specific pricing structures | getScaledQuantity(): ?float | setScaledQuantity(?float scaledQuantity): void |
| `matrixConfig` | [`SubLineItemMatrixConfig`](../../doc/models/sub-line-item-matrix-config.md) | Required | - | getMatrixConfig(): SubLineItemMatrixConfig | setMatrixConfig(SubLineItemMatrixConfig matrixConfig): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\MatrixSubLineItemBuilder;
use ApiReferenceLib\Models\Builders\SubLineItemMatrixConfigBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\SubLineItemGroupingBuilder;

$matrixSubLineItem = MatrixSubLineItemBuilder::init(
    '9.00',
    'Tier One',
    5,
    SubLineItemMatrixConfigBuilder::init(
        [
            'dimension_values0'
        ]
    )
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
    ->scaledQuantity(78.22)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

