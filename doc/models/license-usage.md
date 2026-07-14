
# License Usage

The LicenseUsage resource represents usage and remaining credits for a license over a date range.

When grouped by 'day' only, license_id and external_license_id will be null as the data
is aggregated across all licenses.

*This model accepts additional fields of type array.*

## Structure

`LicenseUsage`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `licenseId` | `?string` | Optional | The unique identifier for the license. Null when grouped by day only. | getLicenseId(): ?string | setLicenseId(?string licenseId): void |
| `subscriptionId` | `string` | Required | The unique identifier for the subscription. | getSubscriptionId(): string | setSubscriptionId(string subscriptionId): void |
| `licenseTypeId` | `string` | Required | The unique identifier for the license type. | getLicenseTypeId(): string | setLicenseTypeId(string licenseTypeId): void |
| `externalLicenseId` | `?string` | Optional | The external identifier for the license. Null when grouped by day only. | getExternalLicenseId(): ?string | setExternalLicenseId(?string externalLicenseId): void |
| `startDate` | `DateTime` | Required | The start date of the usage period. | getStartDate(): \DateTime | setStartDate(\DateTime startDate): void |
| `endDate` | `DateTime` | Required | The end date of the usage period. | getEndDate(): \DateTime | setEndDate(\DateTime endDate): void |
| `allocatedCredits` | `float` | Required | The total credits allocated to this license for the period. | getAllocatedCredits(): float | setAllocatedCredits(float allocatedCredits): void |
| `consumedCredits` | `float` | Required | The credits consumed by this license for the period. | getConsumedCredits(): float | setConsumedCredits(float consumedCredits): void |
| `remainingCredits` | `float` | Required | The remaining credits available for this license (allocated - consumed). | getRemainingCredits(): float | setRemainingCredits(float remainingCredits): void |
| `pricingUnit` | `string` | Required | The pricing unit for the credits (e.g., 'credits'). | getPricingUnit(): string | setPricingUnit(string pricingUnit): void |
| `allocationEligibleCredits` | `?float` | Optional | Credits consumed while the license was active (eligible for individual allocation deduction). | getAllocationEligibleCredits(): ?float | setAllocationEligibleCredits(?float allocationEligibleCredits): void |
| `sharedPoolCredits` | `?float` | Optional | Credits consumed while the license was inactive (draws from shared pool, not individual allocation). | getSharedPoolCredits(): ?float | setSharedPoolCredits(?float sharedPoolCredits): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\LicenseUsageBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;

$licenseUsage = LicenseUsageBuilder::init(
    'subscription_id4',
    'license_type_id8',
    DateTimeHelper::fromSimpleDateRequired('2016-03-13'),
    DateTimeHelper::fromSimpleDateRequired('2016-03-13'),
    33.7,
    178.18,
    145.46,
    'pricing_unit0'
)
    ->licenseId('license_id0')
    ->externalLicenseId('external_license_id4')
    ->allocationEligibleCredits(127.42)
    ->sharedPoolCredits(126.92)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

