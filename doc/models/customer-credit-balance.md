
# Customer Credit Balance

*This model accepts additional fields of type array.*

## Structure

`CustomerCreditBalance`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `array<string,string>` | Required | User specified key-value pairs for the resource. If not present, this defaults to an empty dictionary. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): array | setMetadata(array metadata): void |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `balance` | `float` | Required | - | getBalance(): float | setBalance(float balance): void |
| `effectiveDate` | `?DateTime` | Required | - | getEffectiveDate(): ?\DateTime | setEffectiveDate(?\DateTime effectiveDate): void |
| `expiryDate` | `?DateTime` | Required | - | getExpiryDate(): ?\DateTime | setExpiryDate(?\DateTime expiryDate): void |
| `perUnitCostBasis` | `?string` | Required | - | getPerUnitCostBasis(): ?string | setPerUnitCostBasis(?string perUnitCostBasis): void |
| `status` | [`string(Status3)`](../../doc/models/status-3.md) | Required | - | getStatus(): string | setStatus(string status): void |
| `maximumInitialBalance` | `?float` | Required | - | getMaximumInitialBalance(): ?float | setMaximumInitialBalance(?float maximumInitialBalance): void |
| `filters` | [`BlockPriceFilter[]`](../../doc/models/block-price-filter.md) | Required | - | getFilters(): array | setFilters(array filters): void |
| `creditBlockSource` | [`string(CreditBlockSource)`](../../doc/models/credit-block-source.md) | Required | How this credit block was created: `allocation` (a subscription's recurring credit allocation), `top_up` (an automatic balance-threshold top-up), or `manual` (a manual credit ledger increment, including credits voided or expired off another block). | getCreditBlockSource(): string | setCreditBlockSource(string creditBlockSource): void |
| `creditAllocation` | [`?CreditBlockAllocation`](../../doc/models/credit-block-allocation.md) | Optional | The credit allocation this block was created from, including the catalog item it was allocated for. Null for blocks not created via an allocation. | getCreditAllocation(): ?CreditBlockAllocation | setCreditAllocation(?CreditBlockAllocation creditAllocation): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CustomerCreditBalanceBuilder;
use ApiReferenceLib\Models\Status3;
use ApiReferenceLib\Models\Builders\BlockPriceFilterBuilder;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\CreditBlockSource;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Builders\CreditBlockAllocationBuilder;
use ApiReferenceLib\Models\Builders\CustomExpirationBuilder;
use ApiReferenceLib\Models\DurationUnit1;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;

$customerCreditBalance = CustomerCreditBalanceBuilder::init(
    [
        'key0' => 'metadata9',
        'key1' => 'metadata0'
    ],
    'id4',
    94.08,
    Status3::ACTIVE,
    [
        BlockPriceFilterBuilder::init(
            Operator::INCLUDES,
            [
                'values0',
                'values9'
            ]
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    CreditBlockSource::TOP_UP
)
    ->effectiveDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->expiryDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->perUnitCostBasis('per_unit_cost_basis6')
    ->maximumInitialBalance(103.6)
    ->creditAllocation(
        CreditBlockAllocationBuilder::init(
            'currency4',
            false,
            'item_id6'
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
                        ->build()
                ]
            )
            ->licenseTypeId('license_type_id8')
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

