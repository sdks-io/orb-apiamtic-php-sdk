
# Accounting Sync Configuration

*This model accepts additional fields of type array.*

## Structure

`AccountingSyncConfiguration`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `excluded` | `bool` | Required | - | getExcluded(): bool | setExcluded(bool excluded): void |
| `accountingProviders` | [`AccountingProvider[]`](../../doc/models/accounting-provider.md) | Required | - | getAccountingProviders(): array | setAccountingProviders(array accountingProviders): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\AccountingSyncConfigurationBuilder;
use ApiReferenceLib\Models\Builders\AccountingProviderBuilder;
use ApiReferenceLib\Models\ProviderType;
use ApiReferenceLib\ApiHelper;

$accountingSyncConfiguration = AccountingSyncConfigurationBuilder::init(
    false,
    [
        AccountingProviderBuilder::init(
            ProviderType::QUICKBOOKS
        )
            ->externalProviderId('external_provider_id8')
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

