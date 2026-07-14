
# New License Type Configuration

## Structure

`NewLicenseTypeConfiguration`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `licenseGroupingKey` | `?string` | Optional | The property used to group this price for licensing<br><br>**Constraints**: *Minimum Length*: `1` | getLicenseGroupingKey(): ?string | setLicenseGroupingKey(?string licenseGroupingKey): void |
| `licenseTypeId` | `?string` | Optional | The ID of the license type associated with this price. | getLicenseTypeId(): ?string | setLicenseTypeId(?string licenseTypeId): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewLicenseTypeConfigurationBuilder;

$newLicenseTypeConfiguration = NewLicenseTypeConfigurationBuilder::init()
    ->licenseGroupingKey('license_grouping_key4')
    ->licenseTypeId('license_type_id2')
    ->build();
```

