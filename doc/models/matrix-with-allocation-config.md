
# Matrix with Allocation Config

Configuration for matrix pricing with usage allocation

## Structure

`MatrixWithAllocationConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `dimensions` | `string[]` | Required | One or two event property values to evaluate matrix groups by | getDimensions(): array | setDimensions(array dimensions): void |
| `defaultUnitAmount` | `string` | Required | Default per unit rate for any usage not bucketed into a specified matrix_value | getDefaultUnitAmount(): string | setDefaultUnitAmount(string defaultUnitAmount): void |
| `allocation` | `string` | Required | Usage allocation | getAllocation(): string | setAllocation(string allocation): void |
| `matrixValues` | [`MatrixWithAllocationValueItem[]`](../../doc/models/matrix-with-allocation-value-item.md) | Required | Matrix values configuration<br><br>**Constraints**: *Minimum Items*: `1` | getMatrixValues(): array | setMatrixValues(array matrixValues): void |

## Example

```php
use ApiReferenceLib\Models\Builders\MatrixWithAllocationConfigBuilder;
use ApiReferenceLib\Models\Builders\MatrixWithAllocationValueItemBuilder;

$matrixWithAllocationConfig = MatrixWithAllocationConfigBuilder::init(
    [
        'dimensions0'
    ],
    'default_unit_amount2',
    'allocation2',
    [
        MatrixWithAllocationValueItemBuilder::init(
            'unit_amount6',
            [
                'dimension_values0'
            ]
        )->build()
    ]
)->build();
```

