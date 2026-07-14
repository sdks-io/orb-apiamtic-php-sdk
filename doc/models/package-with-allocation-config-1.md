
# Package with Allocation Config 1

Configuration for package_with_allocation pricing

## Structure

`PackageWithAllocationConfig1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `packageAmount` | `string` | Required | - | getPackageAmount(): string | setPackageAmount(string packageAmount): void |
| `packageSize` | `string` | Required | - | getPackageSize(): string | setPackageSize(string packageSize): void |
| `allocation` | `string` | Required | - | getAllocation(): string | setAllocation(string allocation): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PackageWithAllocationConfig1Builder;

$packageWithAllocationConfig1 = PackageWithAllocationConfig1Builder::init(
    'package_amount2',
    'package_size2',
    'allocation0'
)->build();
```

