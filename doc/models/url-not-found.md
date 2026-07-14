
# Url Not Found

*This model accepts additional fields of type array.*

## Structure

`UrlNotFound`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | `string` | Required, Constant | **Value**: `'https://docs.withorb.com/reference/error-responses#404-url-not-found'` | getType(): string | setType(string type): void |
| `status` | `int` | Required, Constant | **Value**: `404` | getStatus(): int | setStatus(int status): void |
| `detail` | `?string` | Optional | - | getDetail(): ?string | setDetail(?string detail): void |
| `title` | `?string` | Optional | - | getTitle(): ?string | setTitle(?string title): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\UrlNotFoundBuilder;
use ApiReferenceLib\ApiHelper;

$urlNotFound = UrlNotFoundBuilder::init()
    ->detail('detail6')
    ->title('title4')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

