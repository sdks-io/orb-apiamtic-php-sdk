
# Accounting Provider

*This model accepts additional fields of type array.*

## Structure

`AccountingProvider`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `providerType` | [`string(ProviderType)`](../../doc/models/provider-type.md) | Required | - | getProviderType(): string | setProviderType(string providerType): void |
| `externalProviderId` | `?string` | Required | - | getExternalProviderId(): ?string | setExternalProviderId(?string externalProviderId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\AccountingProviderBuilder;
use ApiReferenceLib\Models\ProviderType;
use ApiReferenceLib\ApiHelper;

$accountingProvider = AccountingProviderBuilder::init(
    ProviderType::QUICKBOOKS
)
    ->externalProviderId('external_provider_id6')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

