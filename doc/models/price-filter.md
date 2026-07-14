
# Price Filter

*This model accepts additional fields of type array.*

## Structure

`PriceFilter`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `field` | [`string(Field)`](../../doc/models/field.md) | Required | The property of the price to filter on. | getField(): string | setField(string field): void |
| `operator` | [`string(Operator)`](../../doc/models/operator.md) | Required | Should prices that match the filter be included or excluded. | getOperator(): string | setOperator(string operator): void |
| `values` | `string[]` | Required | The IDs or values that match this filter.<br><br>**Constraints**: *Unique Items Required* | getValues(): array | setValues(array values): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\ApiHelper;

$priceFilter = PriceFilterBuilder::init(
    Field::ITEM_ID,
    Operator::INCLUDES,
    [
        'values8',
        'values9',
        'values0'
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

