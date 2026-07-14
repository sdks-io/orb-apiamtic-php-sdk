
# Minimum Composite Config

Configuration for minimum composite price

## Structure

`MinimumCompositeConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `minimumAmount` | `string` | Required | The minimum amount to apply | getMinimumAmount(): string | setMinimumAmount(string minimumAmount): void |
| `prorated` | `?bool` | Optional | If true, subtotals from this price are prorated based on the service period | getProrated(): ?bool | setProrated(?bool prorated): void |

## Example

```php
use ApiReferenceLib\Models\Builders\MinimumCompositeConfigBuilder;

$minimumCompositeConfig = MinimumCompositeConfigBuilder::init(
    'minimum_amount8'
)
    ->prorated(false)
    ->build();
```

