
# Mutated Subscription Discount Intervals

## Data Type

`AmountDiscountInterval|PercentageDiscountInterval|UsageDiscountInterval|TieredPercentageDiscountInterval`

## Cases

| Type |
|  --- |
| [`AmountDiscountInterval`](../../../doc/models/amount-discount-interval.md) |
| [`PercentageDiscountInterval`](../../../doc/models/percentage-discount-interval.md) |
| [`UsageDiscountInterval`](../../../doc/models/usage-discount-interval.md) |
| [`TieredPercentageDiscountInterval`](../../../doc/models/tiered-percentage-discount-interval.md) |

## AmountDiscountInterval

### Initialization Code

#### Example

```php
$value = AmountDiscountIntervalBuilder::init(
    'amount_discount8',
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    [
        PriceFilterBuilder::init(
            Field::PRICING_UNIT_ID,
            Operator::INCLUDES,
            [
                'values0',
                'values9'
            ]
        )->build()
    ],
    [
        'applies_to_price_interval_ids2'
    ]
)
    ->endDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->build();
```

## PercentageDiscountInterval

### Initialization Code

#### Example

```php
$value = PercentageDiscountIntervalBuilder::init(
    0.15,
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    [
        PriceFilterBuilder::init(
            Field::PRICING_UNIT_ID,
            Operator::INCLUDES,
            [
                'values0',
                'values9'
            ]
        )->build()
    ],
    [
        'applies_to_price_interval_ids8',
        'applies_to_price_interval_ids9'
    ]
)
    ->endDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->build();
```

## UsageDiscountInterval

### Initialization Code

#### Example

```php
$value = UsageDiscountIntervalBuilder::init(
    140.06,
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    [
        PriceFilterBuilder::init(
            Field::PRICING_UNIT_ID,
            Operator::INCLUDES,
            [
                'values0',
                'values9'
            ]
        )->build()
    ],
    [
        'applies_to_price_interval_ids0',
        'applies_to_price_interval_ids9'
    ]
)
    ->endDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->build();
```

## TieredPercentageDiscountInterval

### Initialization Code

#### Example

```php
$value = TieredPercentageDiscountIntervalBuilder::init(
    [
        PercentageTierBuilder::init(
            126.76,
            1
        )->build()
    ],
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    [
        PriceFilterBuilder::init(
            Field::PRICING_UNIT_ID,
            Operator::INCLUDES,
            [
                'values0',
                'values9'
            ]
        )->build()
    ],
    [
        'applies_to_price_interval_ids0'
    ]
)
    ->endDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->build();
```

