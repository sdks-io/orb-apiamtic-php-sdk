
# Block Price Filter

A PriceFilter that only allows item_id field for block filters.

*This model accepts additional fields of type array.*

## Structure

`BlockPriceFilter`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `field` | `string` | Required, Constant | The property of the price the block applies to. Only item_id is supported.<br><br>**Value**: `'item_id'` | getField(): string | setField(string field): void |
| `operator` | [`string(Operator)`](../../doc/models/operator.md) | Required | Should prices that match the filter be included or excluded. | getOperator(): string | setOperator(string operator): void |
| `values` | `string[]` | Required | The IDs or values that match this filter.<br><br>**Constraints**: *Unique Items Required* | getValues(): array | setValues(array values): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\BlockPriceFilterBuilder;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\ApiHelper;

$blockPriceFilter = BlockPriceFilterBuilder::init(
    Operator::INCLUDES,
    [
        'values4',
        'values5'
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

