
# Create Customer Alert Request Params

## Structure

`CreateCustomerAlertRequestParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `thresholds` | [`?(Threshold[])`](../../doc/models/threshold.md) | Optional | The thresholds that define the values at which the alert will be triggered. | getThresholds(): ?array | setThresholds(?array thresholds): void |
| `type` | [`string(Type6)`](../../doc/models/type-6.md) | Required | The type of alert to create. This must be a valid alert type. | getType(): string | setType(string type): void |
| `currency` | `string` | Required | The case sensitive currency or custom pricing unit to use for this alert. | getCurrency(): string | setCurrency(string currency): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CreateCustomerAlertRequestParamsBuilder;
use ApiReferenceLib\Models\Type6;
use ApiReferenceLib\Models\Builders\ThresholdBuilder;
use ApiReferenceLib\ApiHelper;

$createCustomerAlertRequestParams = CreateCustomerAlertRequestParamsBuilder::init(
    Type6::CREDIT_BALANCE_DEPLETED,
    'currency6'
)
    ->thresholds(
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
                ->build(),
            ThresholdBuilder::init(
                88.44
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->build();
```

