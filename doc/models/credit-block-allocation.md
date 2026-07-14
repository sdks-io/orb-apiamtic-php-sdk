
# Credit Block Allocation

The credit allocation that funded a block. Extends the allocation resource
serialized on prices with the catalog-item attribution of the funding price.

*This model accepts additional fields of type array.*

## Structure

`CreditBlockAllocation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `currency` | `string` | Required | - | getCurrency(): string | setCurrency(string currency): void |
| `allowsRollover` | `bool` | Required | - | getAllowsRollover(): bool | setAllowsRollover(bool allowsRollover): void |
| `customExpiration` | [`?CustomExpiration`](../../doc/models/custom-expiration.md) | Required | - | getCustomExpiration(): ?CustomExpiration | setCustomExpiration(?CustomExpiration customExpiration): void |
| `filters` | [`?(PriceFilter[])`](../../doc/models/price-filter.md) | Optional | - | getFilters(): ?array | setFilters(?array filters): void |
| `licenseTypeId` | `?string` | Optional | - | getLicenseTypeId(): ?string | setLicenseTypeId(?string licenseTypeId): void |
| `itemId` | `string` | Required | The ID of the catalog item this block was allocated from, derived from the allocation's price. | getItemId(): string | setItemId(string itemId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CreditBlockAllocationBuilder;
use ApiReferenceLib\Models\Builders\CustomExpirationBuilder;
use ApiReferenceLib\Models\DurationUnit1;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;

$creditBlockAllocation = CreditBlockAllocationBuilder::init(
    'currency6',
    false,
    'item_id4'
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
                ->build()
        ]
    )
    ->licenseTypeId('license_type_id0')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

