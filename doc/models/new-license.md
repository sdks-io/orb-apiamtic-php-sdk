
# New License

## Structure

`NewLicense`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `subscriptionId` | `string` | Required | - | getSubscriptionId(): string | setSubscriptionId(string subscriptionId): void |
| `licenseTypeId` | `string` | Required | - | getLicenseTypeId(): string | setLicenseTypeId(string licenseTypeId): void |
| `externalLicenseId` | `string` | Required | The external identifier for the license. | getExternalLicenseId(): string | setExternalLicenseId(string externalLicenseId): void |
| `startDate` | `?DateTime` | Optional | The start date of the license. If not provided, defaults to start of day today in the customer's timezone. | getStartDate(): ?\DateTime | setStartDate(?\DateTime startDate): void |
| `endDate` | `?DateTime` | Optional | The end date of the license. If not provided, the license will remain active until deactivated. | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewLicenseBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;

$newLicense = NewLicenseBuilder::init(
    'subscription_id4',
    'license_type_id8',
    'external_license_id4'
)
    ->startDate(DateTimeHelper::fromSimpleDate('2026-01-27'))
    ->endDate(DateTimeHelper::fromSimpleDate('2026-01-27'))
    ->build();
```

