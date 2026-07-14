
# Tier Sub Line Item Tier Config

*This model accepts additional fields of type array.*

## Structure

`TierSubLineItemTierConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `firstUnit` | `float` | Required | - | getFirstUnit(): float | setFirstUnit(float firstUnit): void |
| `lastUnit` | `?float` | Required | - | getLastUnit(): ?float | setLastUnit(?float lastUnit): void |
| `unitAmount` | `string` | Required | - | getUnitAmount(): string | setUnitAmount(string unitAmount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\TierSubLineItemTierConfigBuilder;
use ApiReferenceLib\ApiHelper;

$tierSubLineItemTierConfig = TierSubLineItemTierConfigBuilder::init(
    1,
    '3.00'
)
    ->lastUnit(1000)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

