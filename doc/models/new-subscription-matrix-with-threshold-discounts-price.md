
# New Subscription Matrix with Threshold Discounts Price

*This model accepts additional fields of type array.*

## Structure

`NewSubscriptionMatrixWithThresholdDiscountsPrice`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `modelType` | `string` | Required, Constant | The pricing model type<br><br>**Value**: `'matrix_with_threshold_discounts'` | getModelType(): string | setModelType(string modelType): void |
| `matrixWithThresholdDiscountsConfig` | [`MatrixWithThresholdDiscountsConfig1`](../../doc/models/matrix-with-threshold-discounts-config-1.md) | Required | Configuration for matrix_with_threshold_discounts pricing | getMatrixWithThresholdDiscountsConfig(): MatrixWithThresholdDiscountsConfig1 | setMatrixWithThresholdDiscountsConfig(MatrixWithThresholdDiscountsConfig1 matrixWithThresholdDiscountsConfig): void |
| `metadata` | `?array<string,string>` | Optional | User-specified key/value pairs for the resource. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): ?array | setMetadata(?array metadata): void |
| `externalPriceId` | `?string` | Optional | An alias for the price. | getExternalPriceId(): ?string | setExternalPriceId(?string externalPriceId): void |
| `name` | `string` | Required | The name of the price. | getName(): string | setName(string name): void |
| `dimensionalPriceConfiguration` | [`?NewDimensionalPriceConfiguration`](../../doc/models/new-dimensional-price-configuration.md) | Optional | For dimensional price: specifies a price group and dimension values | getDimensionalPriceConfiguration(): ?NewDimensionalPriceConfiguration | setDimensionalPriceConfiguration(?NewDimensionalPriceConfiguration dimensionalPriceConfiguration): void |
| `licenseTypeId` | `?string` | Optional | The ID of the license type to associate with this price. | getLicenseTypeId(): ?string | setLicenseTypeId(?string licenseTypeId): void |
| `billableMetricId` | `?string` | Optional | The id of the billable metric for the price. Only needed if the price is usage-based. | getBillableMetricId(): ?string | setBillableMetricId(?string billableMetricId): void |
| `itemId` | `string` | Required | The id of the item the price will be associated with. | getItemId(): string | setItemId(string itemId): void |
| `billedInAdvance` | `?bool` | Optional | If the Price represents a fixed cost, the price will be billed in-advance if this is true, and in-arrears if this is false. | getBilledInAdvance(): ?bool | setBilledInAdvance(?bool billedInAdvance): void |
| `fixedPriceQuantity` | `?float` | Optional | If the Price represents a fixed cost, this represents the quantity of units applied. | getFixedPriceQuantity(): ?float | setFixedPriceQuantity(?float fixedPriceQuantity): void |
| `invoiceGroupingKey` | `?string` | Optional | The property used to group this price on an invoice<br><br>**Constraints**: *Minimum Length*: `1` | getInvoiceGroupingKey(): ?string | setInvoiceGroupingKey(?string invoiceGroupingKey): void |
| `cadence` | [`string(Cadence)`](../../doc/models/cadence.md) | Required | The cadence to bill for this price on. | getCadence(): string | setCadence(string cadence): void |
| `billingCycleConfiguration` | [`?NewBillingCycleConfiguration`](../../doc/models/new-billing-cycle-configuration.md) | Optional | For custom cadence: specifies the duration of the billing period in days or months. | getBillingCycleConfiguration(): ?NewBillingCycleConfiguration | setBillingCycleConfiguration(?NewBillingCycleConfiguration billingCycleConfiguration): void |
| `invoicingCycleConfiguration` | [`?NewBillingCycleConfiguration`](../../doc/models/new-billing-cycle-configuration.md) | Optional | Within each billing cycle, specifies the cadence at which invoices are produced. If unspecified, a single invoice is produced per billing cycle. | getInvoicingCycleConfiguration(): ?NewBillingCycleConfiguration | setInvoicingCycleConfiguration(?NewBillingCycleConfiguration invoicingCycleConfiguration): void |
| `conversionRate` | `?float` | Optional | The per unit conversion rate of the price currency to the invoicing currency. | getConversionRate(): ?float | setConversionRate(?float conversionRate): void |
| `conversionRateConfig` | `?array` | Optional | The configuration for the rate of the price currency to the invoicing currency. | getConversionRateConfig(): ?array | setConversionRateConfig(?array conversionRateConfig): void |
| `currency` | `?string` | Optional | An ISO 4217 currency string, or custom pricing unit identifier, in which this price is billed. | getCurrency(): ?string | setCurrency(?string currency): void |
| `referenceId` | `?string` | Optional | A transient ID that can be used to reference this price when adding adjustments in the same API call. | getReferenceId(): ?string | setReferenceId(?string referenceId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewSubscriptionMatrixWithThresholdDiscountsPriceBuilder;
use ApiReferenceLib\Models\Builders\MatrixWithThresholdDiscountsConfig1Builder;
use ApiReferenceLib\Models\Builders\MatrixCellBuilder;
use ApiReferenceLib\Models\Builders\ThresholdDiscountGroupBuilder;
use ApiReferenceLib\Models\Cadence;
use ApiReferenceLib\Models\Builders\NewDimensionalPriceConfigurationBuilder;
use ApiReferenceLib\ApiHelper;

$newSubscriptionMatrixWithThresholdDiscountsPrice = NewSubscriptionMatrixWithThresholdDiscountsPriceBuilder::init(
    MatrixWithThresholdDiscountsConfig1Builder::init(
        'first_dimension4',
        'default_unit_amount2',
        [
            MatrixCellBuilder::init(
                'first_dimension_value6',
                'unit_amount6'
            )
                ->secondDimensionValue('second_dimension_value4')
                ->build()
        ]
    )
        ->secondDimension('second_dimension2')
        ->thresholdDiscountGroups(
            [
                ThresholdDiscountGroupBuilder::init(
                    'cell_coordinates6',
                    'threshold_amount0',
                    'below_threshold_discount_percentage6',
                    'above_threshold_discount_percentage4'
                )
                    ->description('description2')
                    ->build(),
                ThresholdDiscountGroupBuilder::init(
                    'cell_coordinates6',
                    'threshold_amount0',
                    'below_threshold_discount_percentage6',
                    'above_threshold_discount_percentage4'
                )
                    ->description('description2')
                    ->build()
            ]
        )
        ->build(),
    'Annual fee',
    'item_id8',
    Cadence::MONTHLY
)
    ->metadata(
        [
            'key0' => 'metadata5'
        ]
    )
    ->externalPriceId('external_price_id4')
    ->dimensionalPriceConfiguration(
        NewDimensionalPriceConfigurationBuilder::init(
            [
                'dimension_values0',
                'dimension_values1',
                'dimension_values2'
            ]
        )
            ->dimensionalPriceGroupId('dimensional_price_group_id2')
            ->externalDimensionalPriceGroupId('external_dimensional_price_group_id6')
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
    ->licenseTypeId('license_type_id2')
    ->billableMetricId('billable_metric_id8')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

