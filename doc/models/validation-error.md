
# Validation Error

*This model accepts additional fields of type array.*

## Structure

`ValidationError`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `idempotencyKey` | `string` | Required | The passed idempotency_key corresponding to the validation_errors | getIdempotencyKey(): string | setIdempotencyKey(string idempotencyKey): void |
| `validationErrors` | `string[]` | Required | An array of strings corresponding to validation failures for this idempotency_key. | getValidationErrors(): array | setValidationErrors(array validationErrors): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ValidationErrorBuilder;
use ApiReferenceLib\ApiHelper;

$validationError = ValidationErrorBuilder::init(
    'idempotency_key4',
    [
        'validation_errors4'
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

