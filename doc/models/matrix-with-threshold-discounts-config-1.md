
# Matrix with Threshold Discounts Config 1

Configuration for matrix_with_threshold_discounts pricing

## Structure

`MatrixWithThresholdDiscountsConfig1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `firstDimension` | `string` | Required | First matrix dimension key. | getFirstDimension(): string | setFirstDimension(string firstDimension): void |
| `secondDimension` | `?string` | Optional | Optional second matrix dimension key. | getSecondDimension(): ?string | setSecondDimension(?string secondDimension): void |
| `defaultUnitAmount` | `string` | Required | Unit price used for usage that does not match any defined matrix cell. | getDefaultUnitAmount(): string | setDefaultUnitAmount(string defaultUnitAmount): void |
| `matrixValues` | [`MatrixCell[]`](../../doc/models/matrix-cell.md) | Required | Per-cell unit prices.<br><br>**Constraints**: *Minimum Items*: `1` | getMatrixValues(): array | setMatrixValues(array matrixValues): void |
| `thresholdDiscountGroups` | [`?(ThresholdDiscountGroup[])`](../../doc/models/threshold-discount-group.md) | Optional | - | getThresholdDiscountGroups(): ?array | setThresholdDiscountGroups(?array thresholdDiscountGroups): void |

## Example

```php
use ApiReferenceLib\Models\Builders\MatrixWithThresholdDiscountsConfig1Builder;
use ApiReferenceLib\Models\Builders\MatrixCellBuilder;
use ApiReferenceLib\Models\Builders\ThresholdDiscountGroupBuilder;

$matrixWithThresholdDiscountsConfig1 = MatrixWithThresholdDiscountsConfig1Builder::init(
    'first_dimension2',
    'default_unit_amount6',
    [
        MatrixCellBuilder::init(
            'first_dimension_value6',
            'unit_amount6'
        )
            ->secondDimensionValue('second_dimension_value4')
            ->build()
    ]
)
    ->secondDimension('second_dimension6')
    ->thresholdDiscountGroups(
        [
            ThresholdDiscountGroupBuilder::init(
                'cell_coordinates6',
                'threshold_amount0',
                'below_threshold_discount_percentage6',
                'above_threshold_discount_percentage4'
            )
                ->description('description2')
                ->build(),
            ThresholdDiscountGroupBuilder::init(
                'cell_coordinates6',
                'threshold_amount0',
                'below_threshold_discount_percentage6',
                'above_threshold_discount_percentage4'
            )
                ->description('description2')
                ->build()
        ]
    )
    ->build();
```

