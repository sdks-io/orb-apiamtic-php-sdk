
# Subscription Schedule Items

*This model accepts additional fields of type array.*

## Structure

`SubscriptionScheduleItems`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`SubscriptionScheduleItem[]`](../../doc/models/subscription-schedule-item.md) | Required | - | getData(): array | setData(array data): void |
| `paginationMetadata` | [`PaginationMetadata`](../../doc/models/pagination-metadata.md) | Required | - | getPaginationMetadata(): PaginationMetadata | setPaginationMetadata(PaginationMetadata paginationMetadata): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\SubscriptionScheduleItemsBuilder;
use ApiReferenceLib\Models\Builders\SubscriptionScheduleItemBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Builders\PlanMinifiedBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\PaginationMetadataBuilder;

$subscriptionScheduleItems = SubscriptionScheduleItemsBuilder::init(
    [
        SubscriptionScheduleItemBuilder::init(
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
            ->build()
    ],
    PaginationMetadataBuilder::init(
        false
    )
        ->nextCursor('next_cursor2')
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build()
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

