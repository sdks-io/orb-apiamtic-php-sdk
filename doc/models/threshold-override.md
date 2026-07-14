
# Threshold Override

A per-group threshold override on a grouped cost alert.

An empty `thresholds` list means the group is silenced (never fires).
A non-empty list fully replaces the default thresholds for that group.

*This model accepts additional fields of type array.*

## Structure

`ThresholdOverride`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `groupValues` | `string[]` | Required | The values of the grouping keys that identify this group. The list length matches the alert's grouping_keys. | getGroupValues(): array | setGroupValues(array groupValues): void |
| `thresholds` | [`Threshold[]`](../../doc/models/threshold.md) | Required | The thresholds applied to this group. An empty list means the group is silenced. | getThresholds(): array | setThresholds(array thresholds): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ThresholdOverrideBuilder;
use ApiReferenceLib\Models\Builders\ThresholdBuilder;
use ApiReferenceLib\ApiHelper;

$thresholdOverride = ThresholdOverrideBuilder::init(
    [
        'group_values5',
        'group_values6'
    ],
    [
        ThresholdBuilder::init(
            88.44
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

