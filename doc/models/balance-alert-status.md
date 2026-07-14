
# Balance Alert Status

Alert status is used to determine if an alert is currently in-alert or not.

*This model accepts additional fields of type array.*

## Structure

`BalanceAlertStatus`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `thresholdValue` | `float` | Required | The value of the threshold that defines the alert status. | getThresholdValue(): float | setThresholdValue(float thresholdValue): void |
| `inAlert` | `bool` | Required | Whether the alert is currently in-alert or not. | getInAlert(): bool | setInAlert(bool inAlert): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\BalanceAlertStatusBuilder;
use ApiReferenceLib\ApiHelper;

$balanceAlertStatus = BalanceAlertStatusBuilder::init(
    114.12,
    false
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

