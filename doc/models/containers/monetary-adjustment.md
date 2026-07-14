
# Monetary Adjustment

## Data Type

`MonetaryUsageDiscountAdjustment|MonetaryAmountDiscountAdjustment|MonetaryPercentageDiscountAdjustment|MonetaryTieredPercentageDiscountAdjustment|MonetaryMinimumAdjustment|MonetaryMaximumAdjustment`

## Cases

| Type |
|  --- |
| [`MonetaryUsageDiscountAdjustment`](../../../doc/models/monetary-usage-discount-adjustment.md) |
| [`MonetaryAmountDiscountAdjustment`](../../../doc/models/monetary-amount-discount-adjustment.md) |
| [`MonetaryPercentageDiscountAdjustment`](../../../doc/models/monetary-percentage-discount-adjustment.md) |
| [`MonetaryTieredPercentageDiscountAdjustment`](../../../doc/models/monetary-tiered-percentage-discount-adjustment.md) |
| [`MonetaryMinimumAdjustment`](../../../doc/models/monetary-minimum-adjustment.md) |
| [`MonetaryMaximumAdjustment`](../../../doc/models/monetary-maximum-adjustment.md) |

## MonetaryUsageDiscountAdjustment

### Initialization Code

#### Example

```php
$value = MonetaryUsageDiscountAdjustmentBuilder::init(
    'id6',
    false,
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
        'applies_to_price_ids4'
    ],
    4.06,
    'amount8'
)
    ->reason('reason8')
    ->replacesAdjustmentId('replaces_adjustment_id6')
    ->build();
```

## MonetaryAmountDiscountAdjustment

### Initialization Code

#### Example

```php
$value = MonetaryAmountDiscountAdjustmentBuilder::init(
    'id6',
    false,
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
        'applies_to_price_ids4',
        'applies_to_price_ids5',
        'applies_to_price_ids6'
    ],
    'amount_discount0',
    'amount8'
)
    ->reason('reason8')
    ->replacesAdjustmentId('replaces_adjustment_id6')
    ->build();
```

## MonetaryPercentageDiscountAdjustment

### Initialization Code

#### Example

```php
$value = MonetaryPercentageDiscountAdjustmentBuilder::init(
    'id6',
    false,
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
        'applies_to_price_ids4',
        'applies_to_price_ids5'
    ],
    1,
    'amount8'
)
    ->reason('reason2')
    ->replacesAdjustmentId('replaces_adjustment_id6')
    ->build();
```

## MonetaryTieredPercentageDiscountAdjustment

### Initialization Code

#### Example

```php
$value = MonetaryTieredPercentageDiscountAdjustmentBuilder::init(
    'id0',
    false,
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
        'applies_to_price_ids8',
        'applies_to_price_ids9'
    ],
    [
        PercentageTierBuilder::init(
            126.76,
            1
        )->build()
    ],
    'amount2'
)
    ->reason('reason4')
    ->replacesAdjustmentId('replaces_adjustment_id0')
    ->build();
```

## MonetaryMinimumAdjustment

### Initialization Code

#### Example

```php
$value = MonetaryMinimumAdjustmentBuilder::init(
    'id8',
    false,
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
        'applies_to_price_ids6',
        'applies_to_price_ids7',
        'applies_to_price_ids8'
    ],
    'minimum_amount6',
    'item_id8',
    'amount0'
)
    ->reason('reason4')
    ->replacesAdjustmentId('replaces_adjustment_id8')
    ->build();
```

## MonetaryMaximumAdjustment

### Initialization Code

#### Example

```php
$value = MonetaryMaximumAdjustmentBuilder::init(
    'id6',
    false,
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
        'applies_to_price_ids4',
        'applies_to_price_ids5'
    ],
    'maximum_amount8',
    'amount8'
)
    ->reason('reason8')
    ->replacesAdjustmentId('replaces_adjustment_id6')
    ->build();
```

