
# Credit Block Invoices Response

*This model accepts additional fields of type array.*

## Structure

`CreditBlockInvoicesResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `block` | [`CreditBlock`](../../doc/models/credit-block.md) | Required | The Credit Block resource models prepaid credits within Orb. | getBlock(): CreditBlock | setBlock(CreditBlock block): void |
| `invoices` | [`InvoiceMinified[]`](../../doc/models/invoice-minified.md) | Required | - | getInvoices(): array | setInvoices(array invoices): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CreditBlockInvoicesResponseBuilder;
use ApiReferenceLib\Models\Builders\CreditBlockBuilder;
use ApiReferenceLib\Models\Status3;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\CreditBlockSource;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Builders\CreditBlockAllocationBuilder;
use ApiReferenceLib\Models\Builders\CustomExpirationBuilder;
use ApiReferenceLib\Models\DurationUnit1;
use ApiReferenceLib\Models\Builders\InvoiceMinifiedBuilder;
use ApiReferenceLib\Models\Status1;
use ApiReferenceLib\Models\Builders\CustomerMinifiedBuilder;
use ApiReferenceLib\Models\Builders\SubscriptionMinifiedBuilder;

$creditBlockInvoicesResponse = CreditBlockInvoicesResponseBuilder::init(
    CreditBlockBuilder::init(
        [
            'key0' => 'metadata9',
            'key1' => 'metadata8'
        ],
        'id2',
        185.36,
        Status3::ACTIVE,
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
        ],
        CreditBlockSource::TOP_UP
    )
        ->effectiveDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
        ->expiryDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
        ->perUnitCostBasis('per_unit_cost_basis2')
        ->maximumInitialBalance(12.32)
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
        ->build(),
    [
        InvoiceMinifiedBuilder::init(
            'id6',
            'invoice_number0',
            Status1::SYNCED,
            CustomerMinifiedBuilder::init(
                'id0'
            )
                ->externalCustomerId('external_customer_id6')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        )
            ->subscription(
                SubscriptionMinifiedBuilder::init(
                    'VDGsT23osdLb84KD'
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

