
# New Billing Cycle Configuration

*This model accepts additional fields of type array.*

## Structure

`NewBillingCycleConfiguration`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `duration` | `int` | Required | The duration of the billing period. | getDuration(): int | setDuration(int duration): void |
| `durationUnit` | [`string(DurationUnit)`](../../doc/models/duration-unit.md) | Required | The unit of billing period duration. | getDurationUnit(): string | setDurationUnit(string durationUnit): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewBillingCycleConfigurationBuilder;
use ApiReferenceLib\Models\DurationUnit;
use ApiReferenceLib\ApiHelper;

$newBillingCycleConfiguration = NewBillingCycleConfigurationBuilder::init(
    178,
    DurationUnit::DAY
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

