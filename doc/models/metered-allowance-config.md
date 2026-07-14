
# Metered Allowance Config

Charges a per-unit rate on consumption above an allowance whose size is itself
metered from usage in the same period. Both quantities come from a single billable
metric, partitioned by `grouping_key`.

The line item shows two sub-lines under one parent: the gross consumption row and
a (negative) allowance credit row. The parent line equals the net charge, never
negative — so adjustments, tax, prepaid credits, and rev rec all behave like any
other usage line.

Use cases: free egress proportional to bytes stored; free outbound bandwidth
proportional to compute hours; free messages proportional to seat count; free
output tokens proportional to input tokens.

## Structure

`MeteredAllowanceConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `groupingKey` | `string` | Required | Event property used to partition the metric into consumption and allowance quantities (e.g. 'event_name'). The metric is queried with this key and the two values below select which partition is which.<br><br>**Constraints**: *Minimum Length*: `1` | getGroupingKey(): string | setGroupingKey(string groupingKey): void |
| `consumptionGroupingValue` | `string` | Required | The grouping_key value whose summed quantity represents consumption (e.g. 'download'). Charged at unit_amount.<br><br>**Constraints**: *Minimum Length*: `1` | getConsumptionGroupingValue(): string | setConsumptionGroupingValue(string consumptionGroupingValue): void |
| `allowanceGroupingValue` | `string` | Required | The grouping_key value whose summed quantity represents the allowance for this period (e.g. 'storage_snapshot' emitting 3 × avg storage). Capped at consumption — credit can never exceed actual usage.<br><br>**Constraints**: *Minimum Length*: `1` | getAllowanceGroupingValue(): string | setAllowanceGroupingValue(string allowanceGroupingValue): void |
| `unitAmount` | `string` | Required | Per-unit price applied to gross consumption and to the allowance credit. | getUnitAmount(): string | setUnitAmount(string unitAmount): void |
| `consumptionDisplayName` | `?string` | Optional | Sub-line label for the gross consumption row (e.g. 'bytes gotten').<br><br>**Default**: `'Consumption'`<br><br>**Constraints**: *Minimum Length*: `1` | getConsumptionDisplayName(): ?string | setConsumptionDisplayName(?string consumptionDisplayName): void |
| `allowanceDisplayName` | `?string` | Optional | Sub-line label for the credit row (e.g. 'Up to 3x free egress').<br><br>**Default**: `'Allowance credit'`<br><br>**Constraints**: *Minimum Length*: `1` | getAllowanceDisplayName(): ?string | setAllowanceDisplayName(?string allowanceDisplayName): void |

## Example

```php
use ApiReferenceLib\Models\Builders\MeteredAllowanceConfigBuilder;

$meteredAllowanceConfig = MeteredAllowanceConfigBuilder::init(
    'grouping_key2',
    'consumption_grouping_value0',
    'allowance_grouping_value0',
    'unit_amount6'
)
    ->consumptionDisplayName('Consumption')
    ->allowanceDisplayName('Allowance credit')
    ->build();
```

