
# Billing Cycle Anchor Configuration

*This model accepts additional fields of type array.*

## Structure

`BillingCycleAnchorConfiguration`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `day` | `int` | Required | The day of the month on which the billing cycle is anchored. If the maximum number of days in a month is greater than this value, the last day of the month is the billing cycle day (e.g. billing_cycle_day=31 for April means the billing period begins on the 30th.<br><br>**Constraints**: `>= 1`, `<= 31` | getDay(): int | setDay(int day): void |
| `month` | `?int` | Optional | The month on which the billing cycle is anchored (e.g. a quarterly price anchored in February would have cycles starting February, May, August, and November).<br><br>**Constraints**: `>= 1`, `<= 12` | getMonth(): ?int | setMonth(?int month): void |
| `year` | `?int` | Optional | The year on which the billing cycle is anchored (e.g. a 2 year billing cycle anchored on 2021 would have cycles starting on 2021, 2023, 2025, etc.). | getYear(): ?int | setYear(?int year): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\BillingCycleAnchorConfigurationBuilder;
use ApiReferenceLib\ApiHelper;

$billingCycleAnchorConfiguration = BillingCycleAnchorConfigurationBuilder::init(
    31
)
    ->month(12)
    ->year(106)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

