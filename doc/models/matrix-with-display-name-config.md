
# Matrix with Display Name Config

Configuration for matrix with display name pricing

## Structure

`MatrixWithDisplayNameConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `dimension` | `string` | Required | Used to determine the unit rate | getDimension(): string | setDimension(string dimension): void |
| `unitAmounts` | [`MatrixWithDisplayNameUnitAmountItem[]`](../../doc/models/matrix-with-display-name-unit-amount-item.md) | Required | Apply per unit pricing to each dimension value<br><br>**Constraints**: *Minimum Items*: `1` | getUnitAmounts(): array | setUnitAmounts(array unitAmounts): void |

## Example

```php
use ApiReferenceLib\Models\Builders\MatrixWithDisplayNameConfigBuilder;
use ApiReferenceLib\Models\Builders\MatrixWithDisplayNameUnitAmountItemBuilder;

$matrixWithDisplayNameConfig = MatrixWithDisplayNameConfigBuilder::init(
    'dimension6',
    [
        MatrixWithDisplayNameUnitAmountItemBuilder::init(
            'display_name6',
            'dimension_value0',
            'unit_amount2'
        )->build()
    ]
)->build();
```

