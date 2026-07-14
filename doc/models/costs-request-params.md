
# Costs Request Params

## Structure

`CostsRequestParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `timeframeStart` | `?DateTime` | Optional | Costs returned are inclusive of `timeframe_start`. | getTimeframeStart(): ?\DateTime | setTimeframeStart(?\DateTime timeframeStart): void |
| `timeframeEnd` | `?DateTime` | Optional | Costs returned are exclusive of `timeframe_end`. | getTimeframeEnd(): ?\DateTime | setTimeframeEnd(?\DateTime timeframeEnd): void |
| `viewMode` | [`?string(ViewMode)`](../../doc/models/view-mode.md) | Optional | Controls whether Orb returns cumulative costs since the start of the billing period, or incremental day-by-day costs. If your customer has minimums or discounts, it's strongly recommended that you use the default cumulative behavior. | getViewMode(): ?string | setViewMode(?string viewMode): void |
| `currency` | `?string` | Optional | The currency or custom pricing unit to use. | getCurrency(): ?string | setCurrency(?string currency): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CostsRequestParamsBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\ViewMode;

$costsRequestParams = CostsRequestParamsBuilder::init()
    ->timeframeStart(DateTimeHelper::fromRfc3339DateTime('2022-02-01T05:00:00Z'))
    ->timeframeEnd(DateTimeHelper::fromRfc3339DateTime('2022-03-01T05:00:00Z'))
    ->viewMode(ViewMode::PERIODIC)
    ->currency('currency2')
    ->build();
```

