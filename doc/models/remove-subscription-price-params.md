
# Remove Subscription Price Params

*This model accepts additional fields of type array.*

## Structure

`RemoveSubscriptionPriceParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `priceId` | `?string` | Optional | The id of the price to remove on the subscription. | getPriceId(): ?string | setPriceId(?string priceId): void |
| `externalPriceId` | `?string` | Optional | The external price id of the price to remove on the subscription. | getExternalPriceId(): ?string | setExternalPriceId(?string externalPriceId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\RemoveSubscriptionPriceParamsBuilder;
use ApiReferenceLib\ApiHelper;

$removeSubscriptionPriceParams = RemoveSubscriptionPriceParamsBuilder::init()
    ->priceId('h74gfhdjvn7ujokd')
    ->externalPriceId('external_price_id')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

