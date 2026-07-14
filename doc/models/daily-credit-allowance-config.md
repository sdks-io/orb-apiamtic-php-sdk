
# Daily Credit Allowance Config

Pricing model that gives a daily credit budget across one or more dimensional rates.

Each event is rated in credits at a per-dimension `unit_amount`. Events are bucketed into
days via an `event_day_property` set on the event (e.g. an ISO date string in the customer's
timezone, supplied at ingest by the customer). Within each day the first `daily_allowance`
credits are free; usage beyond that is charged in full. The allowance does not roll over.

Use cases: shared daily AI-token budgets where different models have different credit costs.

## Structure

`DailyCreditAllowanceConfig`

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
use ApiReferenceLib\Models\Builders\DailyCreditAllowanceConfigBuilder;
use ApiReferenceLib\Models\Builders\DailyCreditAllowanceMatrixValueBuilder;

$dailyCreditAllowanceConfig = DailyCreditAllowanceConfigBuilder::init(
    'event_day_property4',
    [
        'dimensions6'
    ],
    'default_unit_amount8',
    'daily_allowance0',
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

