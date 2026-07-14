
# Address Input

*This model accepts additional fields of type array.*

## Structure

`AddressInput`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `line1` | `?string` | Optional | - | getLine1(): ?string | setLine1(?string line1): void |
| `line2` | `?string` | Optional | - | getLine2(): ?string | setLine2(?string line2): void |
| `city` | `?string` | Optional | - | getCity(): ?string | setCity(?string city): void |
| `state` | `?string` | Optional | - | getState(): ?string | setState(?string state): void |
| `postalCode` | `?string` | Optional | - | getPostalCode(): ?string | setPostalCode(?string postalCode): void |
| `country` | `?string` | Optional | - | getCountry(): ?string | setCountry(?string country): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\AddressInputBuilder;
use ApiReferenceLib\ApiHelper;

$addressInput = AddressInputBuilder::init()
    ->line1('line12')
    ->line2('line24')
    ->city('city0')
    ->state('state4')
    ->postalCode('postal_code2')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

