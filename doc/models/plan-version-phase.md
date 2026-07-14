
# Plan Version Phase

*This model accepts additional fields of type array.*

## Structure

`PlanVersionPhase`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `description` | `?string` | Required | - | getDescription(): ?string | setDescription(?string description): void |
| `duration` | `?int` | Required | How many terms of length `duration_unit` this phase is active for. If null, this phase is evergreen and active indefinitely | getDuration(): ?int | setDuration(?int duration): void |
| `durationUnit` | [`?string(DurationUnit3)`](../../doc/models/duration-unit-3.md) | Required | - | getDurationUnit(): ?string | setDurationUnit(?string durationUnit): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `order` | `int` | Required | Determines the ordering of the phase in a plan's lifecycle. 1 = first phase. | getOrder(): int | setOrder(int order): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PlanVersionPhaseBuilder;
use ApiReferenceLib\Models\DurationUnit3;
use ApiReferenceLib\ApiHelper;

$planVersionPhase = PlanVersionPhaseBuilder::init(
    'id6',
    'name6',
    254
)
    ->description('description4')
    ->duration(146)
    ->durationUnit(DurationUnit3::DAILY)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

