
# Backfill

A backfill represents an update to historical usage data, adding or replacing events in a timeframe.

*This model accepts additional fields of type array.*

## Structure

`Backfill`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `status` | [`string(BackfillStatus)`](../../doc/models/backfill-status.md) | Required | The status of the backfill. | getStatus(): string | setStatus(string status): void |
| `createdAt` | `DateTime` | Required | - | getCreatedAt(): \DateTime | setCreatedAt(\DateTime createdAt): void |
| `timeframeStart` | `DateTime` | Required | - | getTimeframeStart(): \DateTime | setTimeframeStart(\DateTime timeframeStart): void |
| `timeframeEnd` | `DateTime` | Required | - | getTimeframeEnd(): \DateTime | setTimeframeEnd(\DateTime timeframeEnd): void |
| `eventsIngested` | `int` | Required | The number of events ingested in this backfill. | getEventsIngested(): int | setEventsIngested(int eventsIngested): void |
| `closeTime` | `?DateTime` | Required | If in the future, the time at which the backfill will automatically close. If in the past, the time at which the backfill was closed. | getCloseTime(): ?\DateTime | setCloseTime(?\DateTime closeTime): void |
| `revertedAt` | `?DateTime` | Required | The time at which this backfill was reverted. | getRevertedAt(): ?\DateTime | setRevertedAt(?\DateTime revertedAt): void |
| `customerId` | `?string` | Required | The Orb-generated ID of the customer to which this backfill is scoped. If `null`, this backfill is scoped to all customers. | getCustomerId(): ?string | setCustomerId(?string customerId): void |
| `deprecationFilter` | `?string` | Optional | A boolean [computed property](/extensibility/advanced-metrics#computed-properties) used to filter the set of events to deprecate | getDeprecationFilter(): ?string | setDeprecationFilter(?string deprecationFilter): void |
| `replaceExistingEvents` | `bool` | Required | If `true`, existing events in the backfill's timeframe will be replaced with the newly ingested events associated with the backfill. If `false`, newly ingested events will be added to the existing events. | getReplaceExistingEvents(): bool | setReplaceExistingEvents(bool replaceExistingEvents): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\BackfillBuilder;
use ApiReferenceLib\Models\BackfillStatus;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;

$backfill = BackfillBuilder::init(
    'id2',
    BackfillStatus::PENDING,
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    4,
    false
)
    ->closeTime(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->revertedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->customerId('customer_id0')
    ->deprecationFilter('my_numeric_property > 100 AND my_other_property = \'bar\'')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

