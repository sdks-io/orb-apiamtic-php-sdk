
# Coupon

A coupon represents a reusable discount configuration that can be applied either as a fixed or percentage amount to an invoice or subscription. Coupons are activated using a redemption code, which applies the discount to a subscription or invoice. The duration of a coupon determines how long it remains available for use by end users.

*This model accepts additional fields of type array.*

## Structure

`Coupon`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | Also referred to as coupon_id in this documentation. | getId(): string | setId(string id): void |
| `redemptionCode` | `string` | Required | This string can be used to redeem this coupon for a given subscription. | getRedemptionCode(): string | setRedemptionCode(string redemptionCode): void |
| `discount` | [PercentageDiscount](../../doc/models/percentage-discount.md)\|[AmountDiscount](../../doc/models/amount-discount.md) | Required | - | getDiscount(): | setDiscount( discount): void |
| `timesRedeemed` | `int` | Required | The number of times this coupon has been redeemed. | getTimesRedeemed(): int | setTimesRedeemed(int timesRedeemed): void |
| `durationInMonths` | `?int` | Required | This allows for a coupon's discount to apply for a limited time (determined in months); a `null` value here means "unlimited time". | getDurationInMonths(): ?int | setDurationInMonths(?int durationInMonths): void |
| `maxRedemptions` | `?int` | Required | The maximum number of redemptions allowed for this coupon before it is exhausted; `null` here means "unlimited". | getMaxRedemptions(): ?int | setMaxRedemptions(?int maxRedemptions): void |
| `archivedAt` | `?DateTime` | Required | An archived coupon can no longer be redeemed. Active coupons will have a value of null for `archived_at`; this field will be non-null for archived coupons. | getArchivedAt(): ?\DateTime | setArchivedAt(?\DateTime archivedAt): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CouponBuilder;
use ApiReferenceLib\Models\Builders\PercentageDiscountBuilder;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Utils\DateTimeHelper;

$coupon = CouponBuilder::init(
    '7iz2yanVjQoBZhyH',
    'HALFOFF',
    PercentageDiscountBuilder::init(
        0.15
    )
        ->appliesToPriceIds(
            [
                'h74gfhdjvn7ujokd',
                '7hfgtgjnbvc3ujkl'
            ]
        )
        ->filters(
            [
                PriceFilterBuilder::init(
                    Field::PRICING_UNIT_ID,
                    Operator::INCLUDES,
                    [
                        'values0',
                        'values9'
                    ]
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build(),
                PriceFilterBuilder::init(
                    Field::PRICING_UNIT_ID,
                    Operator::INCLUDES,
                    [
                        'values0',
                        'values9'
                    ]
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            ]
        )
        ->reason('reason8')
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    20
)
    ->durationInMonths(12)
    ->maxRedemptions(58)
    ->archivedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

