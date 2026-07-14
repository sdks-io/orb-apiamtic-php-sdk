
# Customer Hierarchy Config

*This model accepts additional fields of type array.*

## Structure

`CustomerHierarchyConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `parentCustomerId` | `?string` | Optional | The ID of the parent customer in the hierarchy. The desired parent customer must not be a child of another customer. | getParentCustomerId(): ?string | setParentCustomerId(?string parentCustomerId): void |
| `childCustomerIds` | `?(string[])` | Optional | A list of child customer IDs to add to the hierarchy. The desired child customers must not already be part of another hierarchy. | getChildCustomerIds(): ?array | setChildCustomerIds(?array childCustomerIds): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CustomerHierarchyConfigBuilder;
use ApiReferenceLib\ApiHelper;

$customerHierarchyConfig = CustomerHierarchyConfigBuilder::init()
    ->parentCustomerId('parent_customer_id0')
    ->childCustomerIds(
        [
            'child_customer_ids7',
            'child_customer_ids6',
            'child_customer_ids5'
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

