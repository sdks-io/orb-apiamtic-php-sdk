
# New Floating Price

New floating price request body params.

## Data Type

`NewFloatingUnitPrice|NewFloatingTieredPrice|NewFloatingBulkPrice|NewFloatingBulkWithFiltersPrice|NewFloatingPackagePrice|NewFloatingMatrixPrice|NewFloatingThresholdTotalAmountPrice|NewFloatingTieredPackagePrice|NewFloatingTieredWithMinimumPrice|NewFloatingGroupedTieredPrice|NewFloatingTieredPackageWithMinimumPrice|NewFloatingPackageWithAllocationPrice|NewFloatingUnitWithPercentPrice|NewFloatingMatrixWithAllocationPrice|NewFloatingMatrixWithThresholdDiscountsPrice|NewFloatingTieredWithProrationPrice|NewFloatingUnitWithProrationPrice|NewFloatingGroupedAllocationPrice|NewFloatingBulkWithProrationPrice|NewFloatingGroupedWithProratedMinimumPrice|NewFloatingGroupedWithMeteredMinimumPrice|NewFloatingGroupedWithMinMaxThresholdsPrice|NewFloatingMatrixWithDisplayNamePrice|NewFloatingGroupedTieredPackagePrice|NewFloatingMaxGroupTieredPackagePrice|NewFloatingScalableMatrixWithUnitPricingPrice|NewFloatingScalableMatrixWithTieredPricingPrice|NewFloatingCumulativeGroupedBulkPrice|NewFloatingCumulativeGroupedAllocationPrice|NewFloatingDailyCreditAllowancePrice|NewFloatingMeteredAllowancePrice|NewFloatingMinimumCompositePrice|NewFloatingPercentCompositePrice|NewFloatingEventOutputPrice`

## Cases

| Type |
|  --- |
| [`NewFloatingUnitPrice`](../../../doc/models/new-floating-unit-price.md) |
| [`NewFloatingTieredPrice`](../../../doc/models/new-floating-tiered-price.md) |
| [`NewFloatingBulkPrice`](../../../doc/models/new-floating-bulk-price.md) |
| [`NewFloatingBulkWithFiltersPrice`](../../../doc/models/new-floating-bulk-with-filters-price.md) |
| [`NewFloatingPackagePrice`](../../../doc/models/new-floating-package-price.md) |
| [`NewFloatingMatrixPrice`](../../../doc/models/new-floating-matrix-price.md) |
| [`NewFloatingThresholdTotalAmountPrice`](../../../doc/models/new-floating-threshold-total-amount-price.md) |
| [`NewFloatingTieredPackagePrice`](../../../doc/models/new-floating-tiered-package-price.md) |
| [`NewFloatingTieredWithMinimumPrice`](../../../doc/models/new-floating-tiered-with-minimum-price.md) |
| [`NewFloatingGroupedTieredPrice`](../../../doc/models/new-floating-grouped-tiered-price.md) |
| [`NewFloatingTieredPackageWithMinimumPrice`](../../../doc/models/new-floating-tiered-package-with-minimum-price.md) |
| [`NewFloatingPackageWithAllocationPrice`](../../../doc/models/new-floating-package-with-allocation-price.md) |
| [`NewFloatingUnitWithPercentPrice`](../../../doc/models/new-floating-unit-with-percent-price.md) |
| [`NewFloatingMatrixWithAllocationPrice`](../../../doc/models/new-floating-matrix-with-allocation-price.md) |
| [`NewFloatingMatrixWithThresholdDiscountsPrice`](../../../doc/models/new-floating-matrix-with-threshold-discounts-price.md) |
| [`NewFloatingTieredWithProrationPrice`](../../../doc/models/new-floating-tiered-with-proration-price.md) |
| [`NewFloatingUnitWithProrationPrice`](../../../doc/models/new-floating-unit-with-proration-price.md) |
| [`NewFloatingGroupedAllocationPrice`](../../../doc/models/new-floating-grouped-allocation-price.md) |
| [`NewFloatingBulkWithProrationPrice`](../../../doc/models/new-floating-bulk-with-proration-price.md) |
| [`NewFloatingGroupedWithProratedMinimumPrice`](../../../doc/models/new-floating-grouped-with-prorated-minimum-price.md) |
| [`NewFloatingGroupedWithMeteredMinimumPrice`](../../../doc/models/new-floating-grouped-with-metered-minimum-price.md) |
| [`NewFloatingGroupedWithMinMaxThresholdsPrice`](../../../doc/models/new-floating-grouped-with-min-max-thresholds-price.md) |
| [`NewFloatingMatrixWithDisplayNamePrice`](../../../doc/models/new-floating-matrix-with-display-name-price.md) |
| [`NewFloatingGroupedTieredPackagePrice`](../../../doc/models/new-floating-grouped-tiered-package-price.md) |
| [`NewFloatingMaxGroupTieredPackagePrice`](../../../doc/models/new-floating-max-group-tiered-package-price.md) |
| [`NewFloatingScalableMatrixWithUnitPricingPrice`](../../../doc/models/new-floating-scalable-matrix-with-unit-pricing-price.md) |
| [`NewFloatingScalableMatrixWithTieredPricingPrice`](../../../doc/models/new-floating-scalable-matrix-with-tiered-pricing-price.md) |
| [`NewFloatingCumulativeGroupedBulkPrice`](../../../doc/models/new-floating-cumulative-grouped-bulk-price.md) |
| [`NewFloatingCumulativeGroupedAllocationPrice`](../../../doc/models/new-floating-cumulative-grouped-allocation-price.md) |
| [`NewFloatingDailyCreditAllowancePrice`](../../../doc/models/new-floating-daily-credit-allowance-price.md) |
| [`NewFloatingMeteredAllowancePrice`](../../../doc/models/new-floating-metered-allowance-price.md) |
| [`NewFloatingMinimumCompositePrice`](../../../doc/models/new-floating-minimum-composite-price.md) |
| [`NewFloatingPercentCompositePrice`](../../../doc/models/new-floating-percent-composite-price.md) |
| [`NewFloatingEventOutputPrice`](../../../doc/models/new-floating-event-output-price.md) |

## NewFloatingUnitPrice

### Initialization Code

#### Example

```php
$value = NewFloatingUnitPriceBuilder::init(
    UnitConfigBuilder::init(
        'unit_amount6'
    )
        ->prorated(false)
        ->build(),
    'Annual fee',
    'item_id4',
    Cadence::ONE_TIME,
    'currency4'
)->build();
```

## NewFloatingTieredPrice

### Initialization Code

#### Example

```php
$value = NewFloatingTieredPriceBuilder::init(
    TieredConfigBuilder::init(
        [
            TierBuilder::init(
                183.82,
                'unit_amount4'
            )->build()
        ]
    )
        ->prorated(false)
        ->build(),
    'Annual fee',
    'item_id2',
    Cadence::ANNUAL,
    'currency2'
)->build();
```

## NewFloatingBulkPrice

### Initialization Code

#### Example

```php
$value = NewFloatingBulkPriceBuilder::init(
    BulkConfigBuilder::init(
        [
            BulkTierBuilder::init(
                'unit_amount4'
            )->build()
        ]
    )->build(),
    'Annual fee',
    'item_id4',
    Cadence::ANNUAL,
    'currency4'
)->build();
```

## NewFloatingBulkWithFiltersPrice

### Initialization Code

#### Example

```php
$value = NewFloatingBulkWithFiltersPriceBuilder::init(
    BulkWithFiltersConfig1Builder::init(
        [
            BulkWithFiltersTierBuilder::init(
                'unit_amount4'
            )->build()
        ],
        [
            FilterRuleBuilder::init(
                'property_key4',
                'property_value8'
            )->build()
        ]
    )->build(),
    'Annual fee',
    'item_id2',
    Cadence::ONE_TIME,
    'currency2'
)->build();
```

## NewFloatingPackagePrice

### Initialization Code

#### Example

```php
$value = NewFloatingPackagePriceBuilder::init(
    PackageConfigBuilder::init(
        'package_amount2',
        50
    )->build(),
    'Annual fee',
    'item_id4',
    Cadence::ANNUAL,
    'currency4'
)->build();
```

## NewFloatingMatrixPrice

### Initialization Code

#### Example

```php
$value = NewFloatingMatrixPriceBuilder::init(
    MatrixConfigBuilder::init(
        [
            'dimensions6',
            'dimensions7',
            'dimensions8'
        ],
        'default_unit_amount8',
        [
            MatrixValueBuilder::init(
                'unit_amount6',
                [
                    'dimension_values0'
                ]
            )->build()
        ]
    )->build(),
    'Annual fee',
    'item_id4',
    Cadence::MONTHLY,
    'currency6'
)->build();
```

## NewFloatingThresholdTotalAmountPrice

### Initialization Code

#### Example

```php
$value = NewFloatingThresholdTotalAmountPriceBuilder::init(
    ThresholdTotalAmountConfig1Builder::init(
        [
            TieredTotalThresholdBuilder::init(
                'threshold8',
                'total_amount6'
            )->build()
        ]
    )
        ->prorate(false)
        ->build(),
    'Annual fee',
    'item_id2',
    Cadence::ANNUAL,
    'currency2'
)->build();
```

## NewFloatingTieredPackagePrice

### Initialization Code

#### Example

```php
$value = NewFloatingTieredPackagePriceBuilder::init(
    TieredPackagePricingConfig1Builder::init(
        [
            TieredPackageTierItemBuilder::init(
                'tier_lower_bound2',
                'per_unit6'
            )->build()
        ],
        'package_size2'
    )->build(),
    'Annual fee',
    'item_id6',
    Cadence::ANNUAL,
    'currency6'
)->build();
```

## NewFloatingTieredWithMinimumPrice

### Initialization Code

#### Example

```php
$value = NewFloatingTieredWithMinimumPriceBuilder::init(
    TieredPricingWithMinimumConfig1Builder::init(
        [
            TieredPricingWithMinimumTierItemBuilder::init(
                'tier_lower_bound2',
                'unit_amount4',
                'minimum_amount4'
            )->build()
        ]
    )->build(),
    'Annual fee',
    'item_id6',
    Cadence::ANNUAL,
    'currency4'
)->build();
```

## NewFloatingGroupedTieredPrice

### Initialization Code

#### Example

```php
$value = NewFloatingGroupedTieredPriceBuilder::init(
    GroupedTieredConfig1Builder::init(
        [
            GroupedTieredTierBuilder::init(
                'tier_lower_bound2',
                'unit_amount4'
            )->build()
        ],
        'grouping_key4'
    )->build(),
    'Annual fee',
    'item_id4',
    Cadence::ANNUAL,
    'currency4'
)->build();
```

## NewFloatingTieredPackageWithMinimumPrice

### Initialization Code

#### Example

```php
$value = NewFloatingTieredPackageWithMinimumPriceBuilder::init(
    TieredPackagePricingWithMinimumConfig1Builder::init(
        [
            TieredPackageWithMinimumTierItemBuilder::init(
                'tier_lower_bound2',
                'per_unit6',
                'minimum_amount4'
            )->build()
        ],
        0.62
    )->build(),
    'Annual fee',
    'item_id2',
    Cadence::ANNUAL,
    'currency2'
)->build();
```

## NewFloatingPackageWithAllocationPrice

### Initialization Code

#### Example

```php
$value = NewFloatingPackageWithAllocationPriceBuilder::init(
    PackageWithAllocationConfig1Builder::init(
        'package_amount8',
        'package_size8',
        'allocation6'
    )->build(),
    'Annual fee',
    'item_id6',
    Cadence::ANNUAL,
    'currency6'
)->build();
```

## NewFloatingUnitWithPercentPrice

### Initialization Code

#### Example

```php
$value = NewFloatingUnitWithPercentPriceBuilder::init(
    UnitWithPercentConfig1Builder::init(
        'unit_amount0',
        'percent8'
    )->build(),
    'Annual fee',
    'item_id6',
    Cadence::ANNUAL,
    'currency6'
)->build();
```

## NewFloatingMatrixWithAllocationPrice

### Initialization Code

#### Example

```php
$value = NewFloatingMatrixWithAllocationPriceBuilder::init(
    MatrixWithAllocationConfig1Builder::init(
        [
            'dimensions2',
            'dimensions3',
            'dimensions4'
        ],
        'default_unit_amount4',
        'allocation4',
        [
            MatrixWithAllocationValueItemBuilder::init(
                'unit_amount6',
                [
                    'dimension_values0'
                ]
            )->build()
        ]
    )->build(),
    'Annual fee',
    'item_id0',
    Cadence::ANNUAL,
    'currency0'
)->build();
```

## NewFloatingMatrixWithThresholdDiscountsPrice

### Initialization Code

#### Example

```php
$value = NewFloatingMatrixWithThresholdDiscountsPriceBuilder::init(
    MatrixWithThresholdDiscountsConfig1Builder::init(
        'first_dimension4',
        'default_unit_amount2',
        [
            MatrixCellBuilder::init(
                'first_dimension_value6',
                'unit_amount6'
            )->build()
        ]
    )->build(),
    'Annual fee',
    'item_id4',
    Cadence::ONE_TIME,
    'currency4'
)->build();
```

## NewFloatingTieredWithProrationPrice

### Initialization Code

#### Example

```php
$value = NewFloatingTieredWithProrationPriceBuilder::init(
    TieredWithProrationConfig1Builder::init(
        [
            TieredWithProrationTierBuilder::init(
                'tier_lower_bound2',
                'unit_amount4'
            )->build()
        ]
    )->build(),
    'Annual fee',
    'item_id2',
    Cadence::MONTHLY,
    'currency8'
)->build();
```

## NewFloatingUnitWithProrationPrice

### Initialization Code

#### Example

```php
$value = NewFloatingUnitWithProrationPriceBuilder::init(
    UnitWithProrationConfig1Builder::init(
        'unit_amount6'
    )->build(),
    'Annual fee',
    'item_id6',
    Cadence::ONE_TIME,
    'currency6'
)->build();
```

## NewFloatingGroupedAllocationPrice

### Initialization Code

#### Example

```php
$value = NewFloatingGroupedAllocationPriceBuilder::init(
    GroupedAllocationConfig1Builder::init(
        'grouping_key8',
        'overage_unit_rate4',
        'allocation4'
    )->build(),
    'Annual fee',
    'item_id8',
    Cadence::MONTHLY,
    'currency8'
)->build();
```

## NewFloatingBulkWithProrationPrice

### Initialization Code

#### Example

```php
$value = NewFloatingBulkWithProrationPriceBuilder::init(
    BulkWithProrationConfig1Builder::init(
        [
            BulkTierWithProrationBuilder::init(
                'unit_amount4'
            )->build()
        ]
    )->build(),
    'Annual fee',
    'item_id4',
    Cadence::ANNUAL,
    'currency4'
)->build();
```

## NewFloatingGroupedWithProratedMinimumPrice

### Initialization Code

#### Example

```php
$value = NewFloatingGroupedWithProratedMinimumPriceBuilder::init(
    GroupedWithProratedMinimumConfig1Builder::init(
        'grouping_key8',
        'unit_rate2',
        'minimum0'
    )->build(),
    'Annual fee',
    'item_id2',
    Cadence::ANNUAL,
    'currency8'
)->build();
```

## NewFloatingGroupedWithMeteredMinimumPrice

### Initialization Code

#### Example

```php
$value = NewFloatingGroupedWithMeteredMinimumPriceBuilder::init(
    GroupedWithMeteredMinimumConfig1Builder::init(
        'grouping_key6',
        'pricing_key0',
        'scaling_key8',
        [
            GroupedWithMeteredMinimumScalingFactorItemBuilder::init(
                'scaling_value4',
                'scaling_factor4'
            )->build()
        ],
        [
            GroupedWithMeteredMinimumUnitAmountItemBuilder::init(
                'pricing_value6',
                'unit_amount2'
            )->build()
        ],
        'minimum_unit_amount4'
    )->build(),
    'Annual fee',
    'item_id6',
    Cadence::ONE_TIME,
    'currency6'
)->build();
```

## NewFloatingGroupedWithMinMaxThresholdsPrice

### Initialization Code

#### Example

```php
$value = NewFloatingGroupedWithMinMaxThresholdsPriceBuilder::init(
    GroupedWithMinMaxThresholdsConfig1Builder::init(
        'grouping_key0',
        'per_unit_rate4',
        'minimum_charge8',
        'maximum_charge4'
    )->build(),
    'Annual fee',
    'item_id8',
    Cadence::ANNUAL,
    'currency8'
)->build();
```

## NewFloatingMatrixWithDisplayNamePrice

### Initialization Code

#### Example

```php
$value = NewFloatingMatrixWithDisplayNamePriceBuilder::init(
    MatrixWithDisplayNameConfig1Builder::init(
        'dimension4',
        [
            MatrixWithDisplayNameUnitAmountItemBuilder::init(
                'display_name6',
                'dimension_value0',
                'unit_amount2'
            )->build()
        ]
    )->build(),
    'Annual fee',
    'item_id6',
    Cadence::ONE_TIME,
    'currency6'
)->build();
```

## NewFloatingGroupedTieredPackagePrice

### Initialization Code

#### Example

```php
$value = NewFloatingGroupedTieredPackagePriceBuilder::init(
    GroupedTieredPackagePricingConfig1Builder::init(
        [
            GroupedTieredPackageTierItemBuilder::init(
                'tier_lower_bound2',
                'per_unit6'
            )->build()
        ],
        'package_size4',
        'grouping_key6'
    )->build(),
    'Annual fee',
    'item_id8',
    Cadence::MONTHLY,
    'currency2'
)->build();
```

## NewFloatingMaxGroupTieredPackagePrice

### Initialization Code

#### Example

```php
$value = NewFloatingMaxGroupTieredPackagePriceBuilder::init(
    MaxGroupTieredPackageConfig1Builder::init(
        [
            MaxGroupTieredTierItemBuilder::init(
                'tier_lower_bound2',
                'unit_amount4'
            )->build()
        ],
        'package_size2',
        'grouping_key4'
    )->build(),
    'Annual fee',
    'item_id0',
    Cadence::ONE_TIME,
    'currency0'
)->build();
```

## NewFloatingScalableMatrixWithUnitPricingPrice

### Initialization Code

#### Example

```php
$value = NewFloatingScalableMatrixWithUnitPricingPriceBuilder::init(
    ScalableMatrixWithUnitPricingConfig1Builder::init(
        'unit_price6',
        'first_dimension2',
        [
            ScalableMatrixWithUnitScalingFactorBuilder::init(
                'first_dimension_value8',
                'scaling_factor8'
            )->build()
        ]
    )
        ->prorate(false)
        ->build(),
    'Annual fee',
    'item_id0',
    Cadence::MONTHLY,
    'currency0'
)->build();
```

## NewFloatingScalableMatrixWithTieredPricingPrice

### Initialization Code

#### Example

```php
$value = NewFloatingScalableMatrixWithTieredPricingPriceBuilder::init(
    ScalableMatrixWithTieredPricingConfig1Builder::init(
        [
            ScalableMatrixWithTieredTierEntryBuilder::init(
                'tier_lower_bound2',
                'unit_amount4'
            )->build()
        ],
        'first_dimension0',
        [
            ScalableMatrixWithTieredScalingFactorBuilder::init(
                'first_dimension_value8',
                'scaling_factor8'
            )->build()
        ]
    )->build(),
    'Annual fee',
    'item_id0',
    Cadence::ONE_TIME,
    'currency0'
)->build();
```

## NewFloatingCumulativeGroupedBulkPrice

### Initialization Code

#### Example

```php
$value = NewFloatingCumulativeGroupedBulkPriceBuilder::init(
    CumulativeGroupedBulkConfig1Builder::init(
        'group6',
        [
            CumulativeGroupedBulkDimensionValueBuilder::init(
                'tier_lower_bound4',
                'grouping_key2',
                'unit_amount6'
            )->build()
        ]
    )->build(),
    'Annual fee',
    'item_id2',
    Cadence::ONE_TIME,
    'currency2'
)->build();
```

## NewFloatingCumulativeGroupedAllocationPrice

### Initialization Code

#### Example

```php
$value = NewFloatingCumulativeGroupedAllocationPriceBuilder::init(
    CumulativeGroupedAllocationConfig1Builder::init(
        'grouping_key0',
        'group_allocation6',
        'cumulative_allocation2',
        'unit_amount4'
    )->build(),
    'Annual fee',
    'item_id4',
    Cadence::ONE_TIME,
    'currency4'
)->build();
```

## NewFloatingDailyCreditAllowancePrice

### Initialization Code

#### Example

```php
$value = NewFloatingDailyCreditAllowancePriceBuilder::init(
    DailyCreditAllowanceConfig1Builder::init(
        'event_day_property0',
        [
            'dimensions0'
        ],
        'default_unit_amount2',
        'daily_allowance6',
        [
            DailyCreditAllowanceMatrixValueBuilder::init(
                'unit_amount6',
                [
                    'dimension_values0'
                ]
            )->build()
        ]
    )->build(),
    'Annual fee',
    'item_id4',
    Cadence::ONE_TIME,
    'currency4'
)->build();
```

## NewFloatingMeteredAllowancePrice

### Initialization Code

#### Example

```php
$value = NewFloatingMeteredAllowancePriceBuilder::init(
    MeteredAllowanceConfig1Builder::init(
        'grouping_key8',
        'consumption_grouping_value6',
        'allowance_grouping_value6',
        'unit_amount2'
    )
        ->consumptionDisplayName('Consumption')
        ->allowanceDisplayName('Allowance credit')
        ->build(),
    'Annual fee',
    'item_id0',
    Cadence::ONE_TIME,
    'currency0'
)->build();
```

## NewFloatingMinimumCompositePrice

### Initialization Code

#### Example

```php
$value = NewFloatingMinimumCompositePriceBuilder::init(
    MinimumCompositeConfig1Builder::init(
        'minimum_amount2'
    )->build(),
    'Annual fee',
    'item_id2',
    Cadence::MONTHLY,
    'currency2'
)->build();
```

## NewFloatingPercentCompositePrice

### Initialization Code

#### Example

```php
$value = NewFloatingPercentCompositePriceBuilder::init(
    PercentCompositeConfig1Builder::init(
        1
    )->build(),
    'Annual fee',
    'item_id8',
    Cadence::MONTHLY,
    'currency8'
)->build();
```

## NewFloatingEventOutputPrice

### Initialization Code

#### Example

```php
$value = NewFloatingEventOutputPriceBuilder::init(
    EventOutputConfig1Builder::init(
        'unit_rating_key2'
    )->build(),
    'Annual fee',
    'item_id6',
    Cadence::ANNUAL,
    'currency4'
)->build();
```

