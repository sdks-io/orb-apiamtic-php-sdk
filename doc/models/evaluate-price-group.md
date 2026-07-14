
# Evaluate Price Group

*This model accepts additional fields of type array.*

## Structure

`EvaluatePriceGroup`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `groupingValues` | array<string\|float\|bool> | Required | This is Array of a container for one-of cases. | getGroupingValues(): array | setGroupingValues(array groupingValues): void |
| `quantity` | `float` | Required | The price's usage quantity for the group | getQuantity(): float | setQuantity(float quantity): void |
| `amount` | `string` | Required | The price's output for the group | getAmount(): string | setAmount(string amount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\EvaluatePriceGroupBuilder;
use ApiReferenceLib\ApiHelper;

$evaluatePriceGroup = EvaluatePriceGroupBuilder::init(
    [
        'String7',
        'String8',
        'String9'
    ],
    250.5,
    'amount6'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

