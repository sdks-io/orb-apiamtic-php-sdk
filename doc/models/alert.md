
# Alert

[Alerts within Orb](/product-catalog/configuring-alerts) monitor spending,
usage, or credit balance and trigger webhooks when a threshold is exceeded.

Alerts created through the API can be scoped to either customers or subscriptions.

*This model accepts additional fields of type array.*

## Structure

`Alert`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | Also referred to as alert_id in this documentation. | getId(): string | setId(string id): void |
| `type` | string([Type](../../doc/models/type.md))\|string([Type](../../doc/models/type.md)1)\|string([Type](../../doc/models/type.md)2) | Required | This is a container for one-of cases. | getType(): string | setType(string type): void |
| `createdAt` | `DateTime` | Required | The creation time of the resource in Orb. | getCreatedAt(): \DateTime | setCreatedAt(\DateTime createdAt): void |
| `enabled` | `bool` | Required | Whether the alert is enabled or disabled. | getEnabled(): bool | setEnabled(bool enabled): void |
| `thresholds` | [`?(Threshold[])`](../../doc/models/threshold.md) | Required | The thresholds that define the conditions under which the alert will be triggered. | getThresholds(): ?array | setThresholds(?array thresholds): void |
| `customer` | [`?CustomerMinified`](../../doc/models/customer-minified.md) | Required | The customer the alert applies to. | getCustomer(): ?CustomerMinified | setCustomer(?CustomerMinified customer): void |
| `plan` | [`?PlanMinifiedWithVersion`](../../doc/models/plan-minified-with-version.md) | Required | The plan the alert applies to. | getPlan(): ?PlanMinifiedWithVersion | setPlan(?PlanMinifiedWithVersion plan): void |
| `subscription` | [`?SubscriptionMinified`](../../doc/models/subscription-minified.md) | Required | The subscription the alert applies to. | getSubscription(): ?SubscriptionMinified | setSubscription(?SubscriptionMinified subscription): void |
| `metric` | [`?BillableMetricMinified`](../../doc/models/billable-metric-minified.md) | Required | The metric the alert applies to. | getMetric(): ?BillableMetricMinified | setMetric(?BillableMetricMinified metric): void |
| `licenseType` | [`?LicenseTypeMinified`](../../doc/models/license-type-minified.md) | Optional | The license type the alert applies to. Only present for license alerts. | getLicenseType(): ?LicenseTypeMinified | setLicenseType(?LicenseTypeMinified licenseType): void |
| `currency` | `?string` | Required | The name of the currency the credit balance or invoice cost is denominated in. | getCurrency(): ?string | setCurrency(?string currency): void |
| `groupingKeys` | `?(string[])` | Optional | The property keys to group cost alerts by. Only present for cost alerts with grouping enabled. | getGroupingKeys(): ?array | setGroupingKeys(?array groupingKeys): void |
| `priceFilters` | [`?(PriceFilter[])`](../../doc/models/price-filter.md) | Optional | Filters scoping which prices are included in grouped cost alert evaluation. | getPriceFilters(): ?array | setPriceFilters(?array priceFilters): void |
| `thresholdOverrides` | [`?(ThresholdOverride[])`](../../doc/models/threshold-override.md) | Optional | Per-group threshold overrides. Each override maps a specific combination of grouping_keys values to a replacement threshold list. Only present for grouped cost alerts that have at least one override. | getThresholdOverrides(): ?array | setThresholdOverrides(?array thresholdOverrides): void |
| `balanceAlertStatus` | [`?(BalanceAlertStatus[])`](../../doc/models/balance-alert-status.md) | Optional | The current status of the alert. This field is only present for credit balance alerts. | getBalanceAlertStatus(): ?array | setBalanceAlertStatus(?array balanceAlertStatus): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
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

$alert = AlertBuilder::init(
    'XuxCbt7x9L82yyeF',
    Type::CREDIT_BALANCE_RECOVERED,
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
            'grouping_keys3',
            'grouping_keys4'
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
                ->build(),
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
                ->build(),
            BalanceAlertStatusBuilder::init(
                138.48,
                false
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            BalanceAlertStatusBuilder::init(
                138.48,
                false
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

