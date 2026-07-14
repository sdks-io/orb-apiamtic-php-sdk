
# New Plan Phase

## Structure

`NewPlanPhase`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `order` | `int` | Required | Determines the ordering of the phase in a plan's lifecycle. 1 = first phase. | getOrder(): int | setOrder(int order): void |
| `duration` | `?int` | Optional | How many terms of length `duration_unit` this phase is active for. If null, this phase is evergreen and active indefinitely<br><br>**Constraints**: `> 0` | getDuration(): ?int | setDuration(?int duration): void |
| `durationUnit` | [`?string(DurationUnit3)`](../../doc/models/duration-unit-3.md) | Optional | - | getDurationUnit(): ?string | setDurationUnit(?string durationUnit): void |
| `alignBillingWithPhaseStartDate` | `?bool` | Optional | Align billing cycle day with phase start date.<br><br>**Default**: `false` | getAlignBillingWithPhaseStartDate(): ?bool | setAlignBillingWithPhaseStartDate(?bool alignBillingWithPhaseStartDate): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewPlanPhaseBuilder;
use ApiReferenceLib\Models\DurationUnit3;

$newPlanPhase = NewPlanPhaseBuilder::init(
    48
)
    ->duration(96)
    ->durationUnit(DurationUnit3::ANNUAL)
    ->alignBillingWithPhaseStartDate(false)
    ->build();
```

