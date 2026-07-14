
# Billing Cycle Configuration

*This model accepts additional fields of type array.*

## Structure

`BillingCycleConfiguration`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `duration` | `int` | Required | - | getDuration(): int | setDuration(int duration): void |
| `durationUnit` | [`string(DurationUnit1)`](../../doc/models/duration-unit-1.md) | Required | - | getDurationUnit(): string | setDurationUnit(string durationUnit): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\BillingCycleConfigurationBuilder;
use ApiReferenceLib\Models\DurationUnit1;
use ApiReferenceLib\ApiHelper;

$billingCycleConfiguration = BillingCycleConfigurationBuilder::init(
    208,
    DurationUnit1::DAY
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

