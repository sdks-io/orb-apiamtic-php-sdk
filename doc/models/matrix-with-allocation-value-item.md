
# Matrix with Allocation Value Item

Configuration for a single matrix value

## Structure

`MatrixWithAllocationValueItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `unitAmount` | `string` | Required | Unit price for the specified dimension_values | getUnitAmount(): string | setUnitAmount(string unitAmount): void |
| `dimensionValues` | `string[]` | Required | One or two matrix keys to filter usage to this Matrix value by. For example, ["region", "tier"] could be used to filter cloud usage by a cloud region and an instance tier. | getDimensionValues(): array | setDimensionValues(array dimensionValues): void |

## Example

```php
use ApiReferenceLib\Models\Builders\MatrixWithAllocationValueItemBuilder;

$matrixWithAllocationValueItem = MatrixWithAllocationValueItemBuilder::init(
    'unit_amount6',
    [
        'dimension_values0',
        'dimension_values1',
        'dimension_values2'
    ]
)->build();
```

