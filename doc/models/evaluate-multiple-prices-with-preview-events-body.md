
# Evaluate Multiple Prices with Preview Events Body

## Structure

`EvaluateMultiplePricesWithPreviewEventsBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `customerId` | `?string` | Optional | The ID of the customer to which this evaluation is scoped. | getCustomerId(): ?string | setCustomerId(?string customerId): void |
| `externalCustomerId` | `?string` | Optional | The external customer ID of the customer to which this evaluation is scoped. | getExternalCustomerId(): ?string | setExternalCustomerId(?string externalCustomerId): void |
| `timeframeStart` | `DateTime` | Required | The inclusive lower bound for event timestamps | getTimeframeStart(): \DateTime | setTimeframeStart(\DateTime timeframeStart): void |
| `timeframeEnd` | `DateTime` | Required | The exclusive upper bound for event timestamps | getTimeframeEnd(): \DateTime | setTimeframeEnd(\DateTime timeframeEnd): void |
| `events` | [`?(PreviewEvent[])`](../../doc/models/preview-event.md) | Optional | List of preview events to use instead of actual usage data<br><br>**Constraints**: *Minimum Items*: `1`, *Maximum Items*: `500` | getEvents(): ?array | setEvents(?array events): void |
| `priceEvaluations` | [`?(PriceEvaluationRequest[])`](../../doc/models/price-evaluation-request.md) | Optional | List of prices to evaluate (max 100)<br><br>**Constraints**: *Minimum Items*: `1`, *Maximum Items*: `100` | getPriceEvaluations(): ?array | setPriceEvaluations(?array priceEvaluations): void |

## Example

```php
use ApiReferenceLib\Models\Builders\EvaluateMultiplePricesWithPreviewEventsBodyBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Builders\PreviewEventBuilder;

$evaluateMultiplePricesWithPreviewEventsBody = EvaluateMultiplePricesWithPreviewEventsBodyBuilder::init(
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->customerId('customer_id0')
    ->externalCustomerId('external_customer_id8')
    ->events(
        [
            null,
            PreviewEventBuilder::init(
                '',
                new \DateTime(),
                []
            )->build(),
            PreviewEventBuilder::init(
                '',
                new \DateTime(),
                []
            )->build()
        ]
    )
    ->priceEvaluations(
        [
            null
        ]
    )
    ->build();
```

