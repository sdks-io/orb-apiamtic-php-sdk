
# Package with Allocation Config

Configuration for package pricing with usage allocation

## Structure

`PackageWithAllocationConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `packageAmount` | `string` | Required | - | getPackageAmount(): string | setPackageAmount(string packageAmount): void |
| `packageSize` | `string` | Required | - | getPackageSize(): string | setPackageSize(string packageSize): void |
| `allocation` | `string` | Required | - | getAllocation(): string | setAllocation(string allocation): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PackageWithAllocationConfigBuilder;

$packageWithAllocationConfig = PackageWithAllocationConfigBuilder::init(
    'package_amount0',
    'package_size0',
    'allocation8'
)->build();
```

