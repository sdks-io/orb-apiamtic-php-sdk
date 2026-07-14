
# Deactivate License

## Structure

`DeactivateLicense`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `endDate` | `?DateTime` | Optional | The date to deactivate the license. If not provided, defaults to end of day today in the customer's timezone. | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |

## Example

```php
use ApiReferenceLib\Models\Builders\DeactivateLicenseBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;

$deactivateLicense = DeactivateLicenseBuilder::init()
    ->endDate(DateTimeHelper::fromSimpleDate('2026-01-27'))
    ->build();
```

