
# Subscription Schedule Item

*This model accepts additional fields of type array.*

## Structure

`SubscriptionScheduleItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `startDate` | `DateTime` | Required | - | getStartDate(): \DateTime | setStartDate(\DateTime startDate): void |
| `endDate` | `?DateTime` | Required | - | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `createdAt` | `DateTime` | Required | - | getCreatedAt(): \DateTime | setCreatedAt(\DateTime createdAt): void |
| `plan` | [`?PlanMinified`](../../doc/models/plan-minified.md) | Required | - | getPlan(): ?PlanMinified | setPlan(?PlanMinified plan): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\SubscriptionScheduleItemBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Builders\PlanMinifiedBuilder;
use ApiReferenceLib\ApiHelper;

$subscriptionScheduleItem = SubscriptionScheduleItemBuilder::init(
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->endDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->plan(
        PlanMinifiedBuilder::init()
            ->id('m2t5akQeh2obwxeU')
            ->externalPlanId('m2t5akQeh2obwxeU')
            ->name('Example plan')
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

