
# Feature Not Available Error

*This model accepts additional fields of type array.*

## Structure

`FeatureNotAvailableError`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | `string` | Required, Constant | **Value**: `'https://docs.withorb.com/reference/error-responses#404-feature-not-available'` | getType(): string | setType(string type): void |
| `status` | `int` | Required, Constant | **Value**: `400` | getStatus(): int | setStatus(int status): void |
| `detail` | `?string` | Optional | - | getDetail(): ?string | setDetail(?string detail): void |
| `title` | `?string` | Optional | - | getTitle(): ?string | setTitle(?string title): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\FeatureNotAvailableErrorBuilder;
use ApiReferenceLib\ApiHelper;

$featureNotAvailableError = FeatureNotAvailableErrorBuilder::init()
    ->detail('detail0')
    ->title('title0')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

