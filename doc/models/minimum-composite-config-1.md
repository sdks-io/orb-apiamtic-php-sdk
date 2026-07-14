
# Minimum Composite Config 1

Configuration for minimum_composite pricing

## Structure

`MinimumCompositeConfig1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `minimumAmount` | `string` | Required | The minimum amount to apply | getMinimumAmount(): string | setMinimumAmount(string minimumAmount): void |
| `prorated` | `?bool` | Optional | If true, subtotals from this price are prorated based on the service period | getProrated(): ?bool | setProrated(?bool prorated): void |

## Example

```php
use ApiReferenceLib\Models\Builders\MinimumCompositeConfig1Builder;

$minimumCompositeConfig1 = MinimumCompositeConfig1Builder::init(
    'minimum_amount4'
)
    ->prorated(false)
    ->build();
```

