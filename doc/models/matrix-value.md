
# Matrix Value

Configuration for a single matrix value

## Structure

`MatrixValue`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `unitAmount` | `string` | Required | Unit price for the specified dimension_values | getUnitAmount(): string | setUnitAmount(string unitAmount): void |
| `dimensionValues` | `string[]` | Required | One or two matrix keys to filter usage to this Matrix value by | getDimensionValues(): array | setDimensionValues(array dimensionValues): void |

## Example

```php
use ApiReferenceLib\Models\Builders\MatrixValueBuilder;

$matrixValue = MatrixValueBuilder::init(
    'unit_amount6',
    [
        'dimension_values0',
        'dimension_values1'
    ]
)->build();
```

