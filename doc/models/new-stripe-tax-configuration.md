
# New Stripe Tax Configuration

*This model accepts additional fields of type array.*

## Structure

`NewStripeTaxConfiguration`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `taxExempt` | `bool` | Required | - | getTaxExempt(): bool | setTaxExempt(bool taxExempt): void |
| `automaticTaxEnabled` | `?bool` | Optional | Whether to automatically calculate tax for this customer. When null, inherits from account-level setting. When true or false, overrides the account setting. | getAutomaticTaxEnabled(): ?bool | setAutomaticTaxEnabled(?bool automaticTaxEnabled): void |
| `taxProvider` | `string` | Required, Constant | **Value**: `'stripe'` | getTaxProvider(): string | setTaxProvider(string taxProvider): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewStripeTaxConfigurationBuilder;
use ApiReferenceLib\ApiHelper;

$newStripeTaxConfiguration = NewStripeTaxConfigurationBuilder::init(
    false
)
    ->automaticTaxEnabled(false)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

