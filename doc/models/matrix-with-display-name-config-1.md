
# Matrix with Display Name Config 1

Configuration for matrix_with_display_name pricing

## Structure

`MatrixWithDisplayNameConfig1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `dimension` | `string` | Required | Used to determine the unit rate | getDimension(): string | setDimension(string dimension): void |
| `unitAmounts` | [`MatrixWithDisplayNameUnitAmountItem[]`](../../doc/models/matrix-with-display-name-unit-amount-item.md) | Required | Apply per unit pricing to each dimension value<br><br>**Constraints**: *Minimum Items*: `1` | getUnitAmounts(): array | setUnitAmounts(array unitAmounts): void |

## Example

```php
use ApiReferenceLib\Models\Builders\MatrixWithDisplayNameConfig1Builder;
use ApiReferenceLib\Models\Builders\MatrixWithDisplayNameUnitAmountItemBuilder;

$matrixWithDisplayNameConfig1 = MatrixWithDisplayNameConfig1Builder::init(
    'dimension8',
    [
        MatrixWithDisplayNameUnitAmountItemBuilder::init(
            'display_name6',
            'dimension_value0',
            'unit_amount2'
        )->build()
    ]
)->build();
```

