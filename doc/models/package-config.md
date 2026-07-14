
# Package Config

Configuration for package pricing

## Structure

`PackageConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `packageAmount` | `string` | Required | A currency amount to rate usage by | getPackageAmount(): string | setPackageAmount(string packageAmount): void |
| `packageSize` | `int` | Required | An integer amount to represent package size. For example, 1000 here would divide usage by 1000 before multiplying by package_amount in rating<br><br>**Constraints**: `>= 1` | getPackageSize(): int | setPackageSize(int packageSize): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PackageConfigBuilder;

$packageConfig = PackageConfigBuilder::init(
    'package_amount8',
    242
)->build();
```

