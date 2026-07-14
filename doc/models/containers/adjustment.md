
# Adjustment

## Data Type

`PlanPhaseUsageDiscountAdjustment|PlanPhaseAmountDiscountAdjustment|PlanPhasePercentageDiscountAdjustment|PlanPhaseTieredPercentageDiscountAdjustment|PlanPhaseMinimumAdjustment|PlanPhaseMaximumAdjustment`

## Cases

| Type |
|  --- |
| [`PlanPhaseUsageDiscountAdjustment`](../../../doc/models/plan-phase-usage-discount-adjustment.md) |
| [`PlanPhaseAmountDiscountAdjustment`](../../../doc/models/plan-phase-amount-discount-adjustment.md) |
| [`PlanPhasePercentageDiscountAdjustment`](../../../doc/models/plan-phase-percentage-discount-adjustment.md) |
| [`PlanPhaseTieredPercentageDiscountAdjustment`](../../../doc/models/plan-phase-tiered-percentage-discount-adjustment.md) |
| [`PlanPhaseMinimumAdjustment`](../../../doc/models/plan-phase-minimum-adjustment.md) |
| [`PlanPhaseMaximumAdjustment`](../../../doc/models/plan-phase-maximum-adjustment.md) |

## PlanPhaseUsageDiscountAdjustment

### Initialization Code

#### Example

```php
$value = PlanPhaseUsageDiscountAdjustmentBuilder::init(
    'id2',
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
        'applies_to_price_ids0',
        'applies_to_price_ids1',
        'applies_to_price_ids2'
    ],
    88.68
)
    ->reason('reason2')
    ->replacesAdjustmentId('replaces_adjustment_id2')
    ->planPhaseOrder(218)
    ->build();
```

## PlanPhaseAmountDiscountAdjustment

### Initialization Code

#### Example

```php
$value = PlanPhaseAmountDiscountAdjustmentBuilder::init(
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
    'amount_discount2'
)
    ->reason('reason6')
    ->replacesAdjustmentId('replaces_adjustment_id8')
    ->planPhaseOrder(56)
    ->build();
```

## PlanPhasePercentageDiscountAdjustment

### Initialization Code

#### Example

```php
$value = PlanPhasePercentageDiscountAdjustmentBuilder::init(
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
        'applies_to_price_ids8'
    ],
    1
)
    ->reason('reason6')
    ->replacesAdjustmentId('replaces_adjustment_id0')
    ->planPhaseOrder(34)
    ->build();
```

## PlanPhaseTieredPercentageDiscountAdjustment

### Initialization Code

#### Example

```php
$value = PlanPhaseTieredPercentageDiscountAdjustmentBuilder::init(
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
    [
        PercentageTierBuilder::init(
            126.76,
            1
        )->build()
    ]
)
    ->reason('reason2')
    ->replacesAdjustmentId('replaces_adjustment_id6')
    ->planPhaseOrder(4)
    ->build();
```

## PlanPhaseMinimumAdjustment

### Initialization Code

#### Example

```php
$value = PlanPhaseMinimumAdjustmentBuilder::init(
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
        'applies_to_price_ids7'
    ],
    'minimum_amount4',
    'item_id2'
)
    ->reason('reason6')
    ->replacesAdjustmentId('replaces_adjustment_id8')
    ->planPhaseOrder(38)
    ->build();
```

## PlanPhaseMaximumAdjustment

### Initialization Code

#### Example

```php
$value = PlanPhaseMaximumAdjustmentBuilder::init(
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
    'maximum_amount6'
)
    ->reason('reason6')
    ->replacesAdjustmentId('replaces_adjustment_id8')
    ->planPhaseOrder(194)
    ->build();
```

