
# Plan Version Change

*This model accepts additional fields of type array.*

## Structure

`PlanVersionChange`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | Unique identifier for this plan version change. | getId(): string | setId(string id): void |
| `planId` | `string` | Required | The ID of the plan being migrated. | getPlanId(): string | setPlanId(string planId): void |
| `effectiveTime` | DateTime\|string([EffectiveTime](../../doc/models/effective-time.md))\|null | Required | This is a container for one-of cases. | getEffectiveTime(): | setEffectiveTime( effectiveTime): void |
| `status` | [`string(Status18)`](../../doc/models/status-18.md) | Required | Current status of the migration: 'not_started', 'in_progress', 'completed', 'action_needed', or 'canceled'. | getStatus(): string | setStatus(string status): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PlanVersionChangeBuilder;
use ApiReferenceLib\Models\Status18;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;

$planVersionChange = PlanVersionChangeBuilder::init(
    'id6',
    'plan_id8',
    Status18::COMPLETED
)
    ->effectiveTime(
        DateTimeHelper::fromSimpleDateRequired('2016-03-13')
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

