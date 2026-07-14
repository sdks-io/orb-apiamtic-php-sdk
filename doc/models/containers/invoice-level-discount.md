
# Invoice Level Discount

## Data Type

`PercentageDiscount|AmountDiscount|TrialDiscount|TieredPercentageDiscount`

## Cases

| Type |
|  --- |
| [`PercentageDiscount`](../../../doc/models/percentage-discount.md) |
| [`AmountDiscount`](../../../doc/models/amount-discount.md) |
| [`TrialDiscount`](../../../doc/models/trial-discount.md) |
| [`TieredPercentageDiscount`](../../../doc/models/tiered-percentage-discount.md) |

## PercentageDiscount

### Initialization Code

#### Example

```php
$value = PercentageDiscountBuilder::init(
    0.15
)
    ->appliesToPriceIds(
        [
            'h74gfhdjvn7ujokd',
            '7hfgtgjnbvc3ujkl'
        ]
    )
    ->build();
```

## AmountDiscount

### Initialization Code

#### Example

```php
$value = AmountDiscountBuilder::init(
    'amount_discount8'
)
    ->appliesToPriceIds(
        [
            'h74gfhdjvn7ujokd',
            '7hfgtgjnbvc3ujkl'
        ]
    )
    ->build();
```

## TrialDiscount

### Initialization Code

#### Example

```php
$value = TrialDiscountBuilder::init()
    ->appliesToPriceIds(
        [
            'h74gfhdjvn7ujokd',
            '7hfgtgjnbvc3ujkl'
        ]
    )
    ->build();
```

## TieredPercentageDiscount

### Initialization Code

#### Example

```php
$value = TieredPercentageDiscountBuilder::init(
    [
        PercentageTierBuilder::init(
            126.76,
            1
        )->build()
    ]
)
    ->appliesToPriceIds(
        [
            'h74gfhdjvn7ujokd',
            '7hfgtgjnbvc3ujkl'
        ]
    )
    ->build();
```

