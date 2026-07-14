
# License Usages

*This model accepts additional fields of type array.*

## Structure

`LicenseUsages`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`LicenseUsage[]`](../../doc/models/license-usage.md) | Required | - | getData(): array | setData(array data): void |
| `paginationMetadata` | [`PaginationMetadata`](../../doc/models/pagination-metadata.md) | Required | - | getPaginationMetadata(): PaginationMetadata | setPaginationMetadata(PaginationMetadata paginationMetadata): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\LicenseUsagesBuilder;
use ApiReferenceLib\Models\Builders\LicenseUsageBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\PaginationMetadataBuilder;

$licenseUsages = LicenseUsagesBuilder::init(
    [
        LicenseUsageBuilder::init(
            'subscription_id0',
            'license_type_id4',
            DateTimeHelper::fromSimpleDateRequired('2016-03-13'),
            DateTimeHelper::fromSimpleDateRequired('2016-03-13'),
            166.96,
            55.44,
            22.72,
            'pricing_unit6'
        )
            ->licenseId('license_id6')
            ->externalLicenseId('external_license_id8')
            ->allocationEligibleCredits(4.68)
            ->sharedPoolCredits(4.18)
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    PaginationMetadataBuilder::init(
        false
    )
        ->nextCursor('next_cursor2')
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build()
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

