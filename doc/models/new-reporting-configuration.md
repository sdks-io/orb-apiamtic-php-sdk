
# New Reporting Configuration

*This model accepts additional fields of type array.*

## Structure

`NewReportingConfiguration`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `exempt` | `bool` | Required | - | getExempt(): bool | setExempt(bool exempt): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewReportingConfigurationBuilder;
use ApiReferenceLib\ApiHelper;

$newReportingConfiguration = NewReportingConfigurationBuilder::init(
    false
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

