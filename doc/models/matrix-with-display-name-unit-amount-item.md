
# Matrix with Display Name Unit Amount Item

Configuration for a unit amount item

## Structure

`MatrixWithDisplayNameUnitAmountItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `displayName` | `string` | Required | Display name for this dimension value | getDisplayName(): string | setDisplayName(string displayName): void |
| `dimensionValue` | `string` | Required | The dimension value | getDimensionValue(): string | setDimensionValue(string dimensionValue): void |
| `unitAmount` | `string` | Required | Per unit amount | getUnitAmount(): string | setUnitAmount(string unitAmount): void |

## Example

```php
use ApiReferenceLib\Models\Builders\MatrixWithDisplayNameUnitAmountItemBuilder;

$matrixWithDisplayNameUnitAmountItem = MatrixWithDisplayNameUnitAmountItemBuilder::init(
    'display_name0',
    'dimension_value4',
    'unit_amount6'
)->build();
```

