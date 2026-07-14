
# Matrix Cell

## Structure

`MatrixCell`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `firstDimensionValue` | `string` | Required | - | getFirstDimensionValue(): string | setFirstDimensionValue(string firstDimensionValue): void |
| `secondDimensionValue` | `?string` | Optional | - | getSecondDimensionValue(): ?string | setSecondDimensionValue(?string secondDimensionValue): void |
| `unitAmount` | `string` | Required | - | getUnitAmount(): string | setUnitAmount(string unitAmount): void |

## Example

```php
use ApiReferenceLib\Models\Builders\MatrixCellBuilder;

$matrixCell = MatrixCellBuilder::init(
    'first_dimension_value6',
    'unit_amount6'
)
    ->secondDimensionValue('second_dimension_value4')
    ->build();
```

