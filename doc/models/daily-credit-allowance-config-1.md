
# Daily Credit Allowance Config 1

Configuration for daily_credit_allowance pricing

## Structure

`DailyCreditAllowanceConfig1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `eventDayProperty` | `string` | Required | Event property whose value identifies the day bucket the event belongs to (e.g. 'event_day' set to an ISO date string in the customer's timezone). The allowance resets per distinct value of this property.<br><br>**Constraints**: *Minimum Length*: `1` | getEventDayProperty(): string | setEventDayProperty(string eventDayProperty): void |
| `dimensions` | `string[]` | Required | One or two event property values to evaluate matrix groups by<br><br>**Constraints**: *Minimum Items*: `1`, *Maximum Items*: `2` | getDimensions(): array | setDimensions(array dimensions): void |
| `defaultUnitAmount` | `string` | Required | Default per-unit credit rate for any usage not bucketed into a specified matrix_value | getDefaultUnitAmount(): string | setDefaultUnitAmount(string defaultUnitAmount): void |
| `dailyAllowance` | `string` | Required | Credits granted per day. Lose-it-or-use-it; does not roll over. | getDailyAllowance(): string | setDailyAllowance(string dailyAllowance): void |
| `matrixValues` | [`DailyCreditAllowanceMatrixValue[]`](../../doc/models/daily-credit-allowance-matrix-value.md) | Required | Per-dimension credit rates<br><br>**Constraints**: *Minimum Items*: `1` | getMatrixValues(): array | setMatrixValues(array matrixValues): void |

## Example

```php
use ApiReferenceLib\Models\Builders\DailyCreditAllowanceConfig1Builder;
use ApiReferenceLib\Models\Builders\DailyCreditAllowanceMatrixValueBuilder;

$dailyCreditAllowanceConfig1 = DailyCreditAllowanceConfig1Builder::init(
    'event_day_property0',
    [
        'dimensions0'
    ],
    'default_unit_amount2',
    'daily_allowance6',
    [
        DailyCreditAllowanceMatrixValueBuilder::init(
            'unit_amount6',
            [
                'dimension_values0'
            ]
        )->build()
    ]
)->build();
```

