
# Subscription Trial Info

*This model accepts additional fields of type array.*

## Structure

`SubscriptionTrialInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `endDate` | `?DateTime` | Required | - | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\SubscriptionTrialInfoBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;

$subscriptionTrialInfo = SubscriptionTrialInfoBuilder::init()
    ->endDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

