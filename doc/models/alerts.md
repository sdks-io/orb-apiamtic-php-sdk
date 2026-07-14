
# Alerts

*This model accepts additional fields of type array.*

## Structure

`Alerts`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`Alert[]`](../../doc/models/alert.md) | Required | - | getData(): array | setData(array data): void |
| `paginationMetadata` | [`PaginationMetadata`](../../doc/models/pagination-metadata.md) | Required | - | getPaginationMetadata(): PaginationMetadata | setPaginationMetadata(PaginationMetadata paginationMetadata): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\AlertsBuilder;
use ApiReferenceLib\Models\Builders\AlertBuilder;
use ApiReferenceLib\Models\Type;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Builders\ThresholdBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\CustomerMinifiedBuilder;
use ApiReferenceLib\Models\Builders\PlanMinifiedWithVersionBuilder;
use ApiReferenceLib\Models\Builders\SubscriptionMinifiedBuilder;
use ApiReferenceLib\Models\Builders\BillableMetricMinifiedBuilder;
use ApiReferenceLib\Models\Builders\LicenseTypeMinifiedBuilder;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\Models\Builders\ThresholdOverrideBuilder;
use ApiReferenceLib\Models\Builders\BalanceAlertStatusBuilder;
use ApiReferenceLib\Models\Builders\PaginationMetadataBuilder;

$alerts = AlertsBuilder::init(
    [
        AlertBuilder::init(
            'XuxCbt7x9L82yyeF',
            Type::CREDIT_BALANCE_DROPPED,
            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
            false
        )
            ->thresholds(
                [
                    ThresholdBuilder::init(
                        88.44
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
            ->customer(
                CustomerMinifiedBuilder::init(
                    'id0'
                )
                    ->externalCustomerId('external_customer_id6')
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->plan(
                PlanMinifiedWithVersionBuilder::init(
                    'plan_version2'
                )
                    ->id('m2t5akQeh2obwxeU')
                    ->externalPlanId('m2t5akQeh2obwxeU')
                    ->name('Example plan')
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
            ->metric(
                BillableMetricMinifiedBuilder::init(
                    'id8'
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->licenseType(
                LicenseTypeMinifiedBuilder::init(
                    'id0'
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->currency('currency0')
            ->groupingKeys(
                [
                    'grouping_keys3'
                ]
            )
            ->priceFilters(
                [
                    PriceFilterBuilder::init(
                        Field::PRICING_UNIT_ID,
                        Operator::INCLUDES,
                        [
                            'values0'
                        ]
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
            ->thresholdOverrides(
                [
                    ThresholdOverrideBuilder::init(
                        [
                            'group_values1',
                            'group_values0'
                        ],
                        [
                            ThresholdBuilder::init(
                                88.44
                            )
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build(),
                            ThresholdBuilder::init(
                                88.44
                            )
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build()
                        ]
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build(),
                    ThresholdOverrideBuilder::init(
                        [
                            'group_values1',
                            'group_values0'
                        ],
                        [
                            ThresholdBuilder::init(
                                88.44
                            )
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build(),
                            ThresholdBuilder::init(
                                88.44
                            )
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build()
                        ]
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build(),
                    ThresholdOverrideBuilder::init(
                        [
                            'group_values1',
                            'group_values0'
                        ],
                        [
                            ThresholdBuilder::init(
                                88.44
                            )
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build(),
                            ThresholdBuilder::init(
                                88.44
                            )
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build()
                        ]
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
            ->balanceAlertStatus(
                [
                    BalanceAlertStatusBuilder::init(
                        138.48,
                        false
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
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

