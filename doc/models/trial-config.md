
# Trial Config

*This model accepts additional fields of type array.*

## Structure

`TrialConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `trialPeriod` | `?int` | Required | - | getTrialPeriod(): ?int | setTrialPeriod(?int trialPeriod): void |
| `trialPeriodUnit` | `string` | Required, Constant | **Value**: `'days'` | getTrialPeriodUnit(): string | setTrialPeriodUnit(string trialPeriodUnit): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\TrialConfigBuilder;
use ApiReferenceLib\ApiHelper;

$trialConfig = TrialConfigBuilder::init()
    ->trialPeriod(0)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

