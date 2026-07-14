
# Daily Credit Allowance Matrix Value

Per-dimension credit price for the daily credit allowance model.

## Structure

`DailyCreditAllowanceMatrixValue`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `unitAmount` | `string` | Required | Credits charged per unit of usage matching the specified dimension_values | getUnitAmount(): string | setUnitAmount(string unitAmount): void |
| `dimensionValues` | `string[]` | Required | One or two matrix keys to filter usage to this value by. For example, ["model"] could be used to apply a different credit rate to each AI model. | getDimensionValues(): array | setDimensionValues(array dimensionValues): void |

## Example

```php
use ApiReferenceLib\Models\Builders\DailyCreditAllowanceMatrixValueBuilder;

$dailyCreditAllowanceMatrixValue = DailyCreditAllowanceMatrixValueBuilder::init(
    'unit_amount8',
    [
        'dimension_values2',
        'dimension_values3'
    ]
)->build();
```

