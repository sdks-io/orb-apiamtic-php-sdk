
# Address

*This model accepts additional fields of type array.*

## Structure

`Address`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `line1` | `?string` | Required | - | getLine1(): ?string | setLine1(?string line1): void |
| `line2` | `?string` | Required | - | getLine2(): ?string | setLine2(?string line2): void |
| `city` | `?string` | Required | - | getCity(): ?string | setCity(?string city): void |
| `state` | `?string` | Required | - | getState(): ?string | setState(?string state): void |
| `postalCode` | `?string` | Required | - | getPostalCode(): ?string | setPostalCode(?string postalCode): void |
| `country` | `?string` | Required | - | getCountry(): ?string | setCountry(?string country): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\AddressBuilder;
use ApiReferenceLib\ApiHelper;

$address = AddressBuilder::init()
    ->line1('line18')
    ->line2('line20')
    ->city('city6')
    ->state('state2')
    ->postalCode('postal_code8')
    ->country('country0')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

