
# New Accounting Sync Configuration

*This model accepts additional fields of type array.*

## Structure

`NewAccountingSyncConfiguration`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `excluded` | `?bool` | Optional | - | getExcluded(): ?bool | setExcluded(?bool excluded): void |
| `accountingProviders` | [`?(AccountingProviderConfig[])`](../../doc/models/accounting-provider-config.md) | Optional | - | getAccountingProviders(): ?array | setAccountingProviders(?array accountingProviders): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewAccountingSyncConfigurationBuilder;
use ApiReferenceLib\Models\Builders\AccountingProviderConfigBuilder;
use ApiReferenceLib\Models\ProviderType;
use ApiReferenceLib\ApiHelper;

$newAccountingSyncConfiguration = NewAccountingSyncConfigurationBuilder::init()
    ->excluded(false)
    ->accountingProviders(
        [
            AccountingProviderConfigBuilder::init(
                ProviderType::QUICKBOOKS,
                'external_provider_id8'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            AccountingProviderConfigBuilder::init(
                ProviderType::QUICKBOOKS,
                'external_provider_id8'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            AccountingProviderConfigBuilder::init(
                ProviderType::QUICKBOOKS,
                'external_provider_id8'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

