
# Edit Price Interval Params

*This model accepts additional fields of type array.*

## Structure

`EditPriceIntervalParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `usageCustomerIds` | `?(string[])` | Optional | A list of customer IDs whose usage events will be aggregated and billed under this subscription. By default, a subscription only considers usage events associated with its attached customer's customer_id. When usage_customer_ids is provided, the subscription includes usage events from the specified customers only. Provided usage_customer_ids must be either the customer for this subscription itself, or any of that customer's children. | getUsageCustomerIds(): ?array | setUsageCustomerIds(?array usageCustomerIds): void |
| `filter` | `?string` | Optional | An additional filter to apply to usage queries. This filter must be expressed as a boolean [computed property](/extensibility/advanced-metrics#computed-properties). If null, usage queries will not include any additional filter. | getFilter(): ?string | setFilter(?string filter): void |
| `priceIntervalId` | `string` | Required | The id of the price interval to edit. | getPriceIntervalId(): string | setPriceIntervalId(string priceIntervalId): void |
| `startDate` | DateTime\|string([StartOfTerm](../../doc/models/start-of-term.md))\|string([EndOfTerm](../../doc/models/end-of-term.md))\|null | Optional | This is a container for one-of cases. | getStartDate(): | setStartDate( startDate): void |
| `endDate` | DateTime\|string([StartOfTerm](../../doc/models/start-of-term.md))\|string([EndOfTerm](../../doc/models/end-of-term.md))\|null | Optional | This is a container for one-of cases. | getEndDate(): | setEndDate( endDate): void |
| `fixedFeeQuantityTransitions` | [`?(PriceIntervalFixedFeeQuantityTransitionParams[])`](../../doc/models/price-interval-fixed-fee-quantity-transition-params.md) | Optional | A list of fixed fee quantity transitions to use for this price interval. Note that this list will overwrite all existing fixed fee quantity transitions on the price interval. | getFixedFeeQuantityTransitions(): ?array | setFixedFeeQuantityTransitions(?array fixedFeeQuantityTransitions): void |
| `billingCycleDay` | `?int` | Optional | The updated billing cycle day for this price interval. If not specified, the billing cycle day will not be updated. Note that overlapping price intervals must have the same billing cycle day. | getBillingCycleDay(): ?int | setBillingCycleDay(?int billingCycleDay): void |
| `canDeferBilling` | `?bool` | Optional | If true, an in-arrears price interval ending mid-cycle will defer billing the final line item until the next scheduled invoice. If false, it will be billed on its end date. | getCanDeferBilling(): ?bool | setCanDeferBilling(?bool canDeferBilling): void |
| `metricParameterOverrides` | `?array` | Optional | Override values for parameterized billable metric variables. Keys are parameter names, values are the override values (number or string). | getMetricParameterOverrides(): ?array | setMetricParameterOverrides(?array metricParameterOverrides): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\EditPriceIntervalParamsBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Builders\PriceIntervalFixedFeeQuantityTransitionParamsBuilder;
use ApiReferenceLib\ApiHelper;

$editPriceIntervalParams = EditPriceIntervalParamsBuilder::init(
    'sdfs6wdjvn7ujokd'
)
    ->usageCustomerIds(
        [
            'usage_customer_ids4'
        ]
    )
    ->filter('my_property > 100 AND my_other_property = \'bar\'')
    ->startDate(
        DateTimeHelper::fromSimpleDateRequired('2023-05-01')
    )
    ->endDate(
        DateTimeHelper::fromSimpleDateRequired('2023-07-10')
    )
    ->fixedFeeQuantityTransitions(
        [
            PriceIntervalFixedFeeQuantityTransitionParamsBuilder::init(
                72,
                DateTimeHelper::fromSimpleDateRequired('2016-03-13')
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

