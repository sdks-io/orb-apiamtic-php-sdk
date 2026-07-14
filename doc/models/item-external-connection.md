
# Item External Connection

Represents a connection between an Item and an external system for invoicing or tax calculation purposes.

*This model accepts additional fields of type array.*

## Structure

`ItemExternalConnection`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `externalConnectionName` | string([ExternalConnectionName](../../doc/models/external-connection-name.md))\|string([ExternalConnectionName](../../doc/models/external-connection-name.md)1) | Required | This is a container for one-of cases. | getExternalConnectionName(): string | setExternalConnectionName(string externalConnectionName): void |
| `externalEntityId` | `string` | Required | The identifier of this item in the external system. | getExternalEntityId(): string | setExternalEntityId(string externalEntityId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ItemExternalConnectionBuilder;
use ApiReferenceLib\Models\ExternalConnectionName;
use ApiReferenceLib\ApiHelper;

$itemExternalConnection = ItemExternalConnectionBuilder::init(
    ExternalConnectionName::QUICKBOOKS,
    'external_entity_id2'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

