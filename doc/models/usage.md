
# Usage

*This model accepts additional fields of type array.*

## Structure

`Usage`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `quantity` | `float` | Required | - | getQuantity(): float | setQuantity(float quantity): void |
| `timeframeStart` | `DateTime` | Required | - | getTimeframeStart(): \DateTime | setTimeframeStart(\DateTime timeframeStart): void |
| `timeframeEnd` | `DateTime` | Required | - | getTimeframeEnd(): \DateTime | setTimeframeEnd(\DateTime timeframeEnd): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\UsageBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;

$usage = UsageBuilder::init(
    162.34,
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

