
# New Allocation Price

*This model accepts additional fields of type array.*

## Structure

`NewAllocationPrice`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `?array<string,string>` | Optional | User-specified key/value pairs for the resource. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): ?array | setMetadata(?array metadata): void |
| `currency` | `string` | Required | An ISO 4217 currency string or a custom pricing unit identifier in which to bill this price. | getCurrency(): string | setCurrency(string currency): void |
| `amount` | `string` | Required | An amount of the currency to allocate to the customer at the specified cadence. | getAmount(): string | setAmount(string amount): void |
| `cadence` | [`string(Cadence34)`](../../doc/models/cadence-34.md) | Required | The cadence at which to allocate the amount to the customer. | getCadence(): string | setCadence(string cadence): void |
| `expiresAtEndOfCadence` | `?bool` | Optional | Whether the allocated amount should expire at the end of the cadence or roll over to the next period. Set to null if using custom_expiration. | getExpiresAtEndOfCadence(): ?bool | setExpiresAtEndOfCadence(?bool expiresAtEndOfCadence): void |
| `customExpiration` | [`?CustomExpiration`](../../doc/models/custom-expiration.md) | Optional | The custom expiration for the allocation. | getCustomExpiration(): ?CustomExpiration | setCustomExpiration(?CustomExpiration customExpiration): void |
| `filters` | [`?(BlockPriceFilter[])`](../../doc/models/block-price-filter.md) | Optional | The filters that determine which items the allocation applies to. | getFilters(): ?array | setFilters(?array filters): void |
| `perUnitCostBasis` | `?string` | Optional | The (per-unit) cost basis of each created block. If non-zero, a customer will be invoiced according to the quantity and per unit cost basis specified for the allocation each cadence.<br><br>**Default**: `'0.00'` | getPerUnitCostBasis(): ?string | setPerUnitCostBasis(?string perUnitCostBasis): void |
| `itemId` | `?string` | Optional | The item ID that line items representing charges for this allocation will be associated with. If not provided, the default allocation item for the currency will be used (e.g. 'Included Allocation (USD)'). | getItemId(): ?string | setItemId(?string itemId): void |
| `licenseTypeId` | `?string` | Optional | The license type ID to associate the price with license allocation. | getLicenseTypeId(): ?string | setLicenseTypeId(?string licenseTypeId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewAllocationPriceBuilder;
use ApiReferenceLib\Models\Cadence34;
use ApiReferenceLib\Models\Builders\CustomExpirationBuilder;
use ApiReferenceLib\Models\DurationUnit1;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\BlockPriceFilterBuilder;
use ApiReferenceLib\Models\Operator;

$newAllocationPrice = NewAllocationPriceBuilder::init(
    'USD',
    '10.00',
    Cadence34::MONTHLY
)
    ->metadata(
        [
            'key0' => 'metadata7'
        ]
    )
    ->expiresAtEndOfCadence(false)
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
            BlockPriceFilterBuilder::init(
                Operator::INCLUDES,
                [
                    'values0',
                    'values9'
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            BlockPriceFilterBuilder::init(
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
    ->perUnitCostBasis('0.00')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

