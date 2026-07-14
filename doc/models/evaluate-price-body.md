
# Evaluate Price Body

## Structure

`EvaluatePriceBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `customerId` | `?string` | Optional | The ID of the customer to which this evaluation is scoped. | getCustomerId(): ?string | setCustomerId(?string customerId): void |
| `externalCustomerId` | `?string` | Optional | The external customer ID of the customer to which this evaluation is scoped. | getExternalCustomerId(): ?string | setExternalCustomerId(?string externalCustomerId): void |
| `timeframeStart` | `DateTime` | Required | The inclusive lower bound for event timestamps | getTimeframeStart(): \DateTime | setTimeframeStart(\DateTime timeframeStart): void |
| `timeframeEnd` | `DateTime` | Required | The exclusive upper bound for event timestamps | getTimeframeEnd(): \DateTime | setTimeframeEnd(\DateTime timeframeEnd): void |
| `filter` | `?string` | Optional | A boolean [computed property](/extensibility/advanced-metrics#computed-properties) used to filter the underlying billable metric | getFilter(): ?string | setFilter(?string filter): void |
| `groupingKeys` | `?(string[])` | Optional | Properties (or [computed properties](/extensibility/advanced-metrics#computed-properties)) used to group the underlying billable metric | getGroupingKeys(): ?array | setGroupingKeys(?array groupingKeys): void |
| `metricParameterOverrides` | `?array` | Optional | Optional overrides for parameterized billable metric parameters. If the metric has parameter definitions and no overrides are provided, defaults will be used. | getMetricParameterOverrides(): ?array | setMetricParameterOverrides(?array metricParameterOverrides): void |

## Example

```php
use ApiReferenceLib\Models\Builders\EvaluatePriceBodyBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;

$evaluatePriceBody = EvaluatePriceBodyBuilder::init(
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->customerId('customer_id8')
    ->externalCustomerId('external_customer_id6')
    ->filter('my_numeric_property > 100 AND my_other_property = \'bar\'')
    ->groupingKeys(
        [
            'case when my_event_type = \'foo\' then true else false end'
        ]
    )
    ->metricParameterOverrides(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

