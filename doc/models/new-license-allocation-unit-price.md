
# New License Allocation Unit Price

*This model accepts additional fields of type array.*

## Structure

`NewLicenseAllocationUnitPrice`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `modelType` | `string` | Required, Constant | The pricing model type<br><br>**Value**: `'unit'` | getModelType(): string | setModelType(string modelType): void |
| `unitConfig` | [`UnitConfig`](../../doc/models/unit-config.md) | Required | Configuration for unit pricing | getUnitConfig(): UnitConfig | setUnitConfig(UnitConfig unitConfig): void |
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
| `licenseAllocations` | [`NewLicenseAllocation[]`](../../doc/models/new-license-allocation.md) | Required | License allocations to associate with this price. Each entry defines a per-license credit pool granted each cadence. Requires license_type_id or license_type_configuration to be set. | getLicenseAllocations(): array | setLicenseAllocations(array licenseAllocations): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewLicenseAllocationUnitPriceBuilder;
use ApiReferenceLib\Models\Builders\UnitConfigBuilder;
use ApiReferenceLib\Models\Cadence;
use ApiReferenceLib\Models\Builders\NewLicenseAllocationBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\NewDimensionalPriceConfigurationBuilder;

$newLicenseAllocationUnitPrice = NewLicenseAllocationUnitPriceBuilder::init(
    UnitConfigBuilder::init(
        'unit_amount6'
    )
        ->prorated(false)
        ->build(),
    'Annual fee',
    'item_id0',
    Cadence::ANNUAL,
    [
        NewLicenseAllocationBuilder::init(
            'currency4',
            'amount6'
        )
            ->writeOffOverage(false)
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->metadata(
        [
            'key0' => 'metadata3',
            'key1' => 'metadata4',
            'key2' => 'metadata5'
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
    ->licenseTypeId('license_type_id4')
    ->billableMetricId('billable_metric_id0')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

