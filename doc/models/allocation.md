
# Allocation

*This model accepts additional fields of type array.*

## Structure

`Allocation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `currency` | `string` | Required | - | getCurrency(): string | setCurrency(string currency): void |
| `allowsRollover` | `bool` | Required | - | getAllowsRollover(): bool | setAllowsRollover(bool allowsRollover): void |
| `customExpiration` | [`?CustomExpiration`](../../doc/models/custom-expiration.md) | Required | - | getCustomExpiration(): ?CustomExpiration | setCustomExpiration(?CustomExpiration customExpiration): void |
| `filters` | [`?(PriceFilter[])`](../../doc/models/price-filter.md) | Optional | - | getFilters(): ?array | setFilters(?array filters): void |
| `licenseTypeId` | `?string` | Optional | - | getLicenseTypeId(): ?string | setLicenseTypeId(?string licenseTypeId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\AllocationBuilder;
use ApiReferenceLib\Models\Builders\CustomExpirationBuilder;
use ApiReferenceLib\Models\DurationUnit1;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;

$allocation = AllocationBuilder::init(
    'currency2',
    false
)
    ->customExpiration(
        CustomExpirationBuilder::init(
            26,
            DurationUnit1::DAY
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
    ->filters(
        [
            PriceFilterBuilder::init(
                Field::PRICING_UNIT_ID,
                Operator::INCLUDES,
                [
                    'values0',
                    'values9'
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            PriceFilterBuilder::init(
                Field::PRICING_UNIT_ID,
                Operator::INCLUDES,
                [
                    'values0',
                    'values9'
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            PriceFilterBuilder::init(
                Field::PRICING_UNIT_ID,
                Operator::INCLUDES,
                [
                    'values0',
                    'values9'
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->licenseTypeId('license_type_id2')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

