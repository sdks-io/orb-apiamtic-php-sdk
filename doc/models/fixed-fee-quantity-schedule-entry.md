
# Fixed Fee Quantity Schedule Entry

*This model accepts additional fields of type array.*

## Structure

`FixedFeeQuantityScheduleEntry`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `priceId` | `string` | Required | - | getPriceId(): string | setPriceId(string priceId): void |
| `startDate` | `DateTime` | Required | - | getStartDate(): \DateTime | setStartDate(\DateTime startDate): void |
| `endDate` | `?DateTime` | Required | - | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `quantity` | `float` | Required | - | getQuantity(): float | setQuantity(float quantity): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\FixedFeeQuantityScheduleEntryBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;

$fixedFeeQuantityScheduleEntry = FixedFeeQuantityScheduleEntryBuilder::init(
    'price_id4',
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    244.76
)
    ->endDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

