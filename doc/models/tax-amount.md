
# Tax Amount

*This model accepts additional fields of type array.*

## Structure

`TaxAmount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `taxRateDescription` | `string` | Required | The human-readable description of the applied tax rate. | getTaxRateDescription(): string | setTaxRateDescription(string taxRateDescription): void |
| `taxRatePercentage` | `?string` | Required | The tax rate percentage, out of 100. | getTaxRatePercentage(): ?string | setTaxRatePercentage(?string taxRatePercentage): void |
| `amount` | `string` | Required | The amount of additional tax incurred by this tax rate. | getAmount(): string | setAmount(string amount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\TaxAmountBuilder;
use ApiReferenceLib\ApiHelper;

$taxAmount = TaxAmountBuilder::init(
    'tax_rate_description6',
    'amount0'
)
    ->taxRatePercentage('tax_rate_percentage2')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

