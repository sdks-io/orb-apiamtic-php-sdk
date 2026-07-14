
# Matrix Config

Configuration for matrix pricing

## Structure

`MatrixConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `dimensions` | `string[]` | Required | One or two event property values to evaluate matrix groups by | getDimensions(): array | setDimensions(array dimensions): void |
| `defaultUnitAmount` | `string` | Required | Default per unit rate for any usage not bucketed into a specified matrix_value | getDefaultUnitAmount(): string | setDefaultUnitAmount(string defaultUnitAmount): void |
| `matrixValues` | [`MatrixValue[]`](../../doc/models/matrix-value.md) | Required | Matrix values configuration<br><br>**Constraints**: *Minimum Items*: `1` | getMatrixValues(): array | setMatrixValues(array matrixValues): void |

## Example

```php
use ApiReferenceLib\Models\Builders\MatrixConfigBuilder;
use ApiReferenceLib\Models\Builders\MatrixValueBuilder;

$matrixConfig = MatrixConfigBuilder::init(
    [
        'dimensions4'
    ],
    'default_unit_amount6',
    [
        MatrixValueBuilder::init(
            'unit_amount6',
            [
                'dimension_values0'
            ]
        )->build()
    ]
)->build();
```

