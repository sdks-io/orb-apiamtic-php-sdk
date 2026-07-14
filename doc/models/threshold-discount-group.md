
# Threshold Discount Group

## Structure

`ThresholdDiscountGroup`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `description` | `?string` | Optional | - | getDescription(): ?string | setDescription(?string description): void |
| `cellCoordinates` | `string` | Required | Semicolon-separated list of matrix cell coordinates targeted by this group. Each coordinate is `first,second` when the matrix has two dimensions, or just `first` for a single-dimension matrix. Example: `blue,circle;green,triangle`. | getCellCoordinates(): string | setCellCoordinates(string cellCoordinates): void |
| `thresholdAmount` | `string` | Required | - | getThresholdAmount(): string | setThresholdAmount(string thresholdAmount): void |
| `belowThresholdDiscountPercentage` | `string` | Required | Discount rate applied to spend at or below the threshold. Set to 0 for no baseline discount. | getBelowThresholdDiscountPercentage(): string | setBelowThresholdDiscountPercentage(string belowThresholdDiscountPercentage): void |
| `aboveThresholdDiscountPercentage` | `string` | Required | Discount rate applied to spend above the threshold. | getAboveThresholdDiscountPercentage(): string | setAboveThresholdDiscountPercentage(string aboveThresholdDiscountPercentage): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ThresholdDiscountGroupBuilder;

$thresholdDiscountGroup = ThresholdDiscountGroupBuilder::init(
    'cell_coordinates6',
    'threshold_amount8',
    'below_threshold_discount_percentage8',
    'above_threshold_discount_percentage2'
)
    ->description('description0')
    ->build();
```

