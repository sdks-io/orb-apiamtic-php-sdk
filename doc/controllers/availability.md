# Availability

```php
$availabilityApi = $client->getAvailabilityApi();
```

## Class Name

`AvailabilityApi`


# Ping

This endpoint allows you to test your connection to the Orb API and check the validity of your API key, passed in
the Authorization header. This is particularly useful for checking that your environment is set up properly, and is
a great choice for connectors and integrations.

This API does not have any side-effects or return any Orb resources.

```php
function ping(): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`PingResponse`](../../doc/models/ping-response.md).

## Example Usage

```php
$availabilityApi = $client->getAvailabilityApi();
$apiResponse = $availabilityApi->ping();

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'PingResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | `ApiException` |
| 401 | Unauthorized | [`AuthorizationErrorException`](../../doc/models/authorization-error-exception.md) |
| 404 | Not Found | `ApiException` |
| 409 | Conflict | [`IdempotencyRequestMismatchException`](../../doc/models/idempotency-request-mismatch-exception.md) |
| 413 | Content Too Large | `ApiException` |
| 429 | Too Many Requests | [`TooManyRequestsException`](../../doc/models/too-many-requests-exception.md) |
| 500 | Internal Server Error | [`ServerErrorException`](../../doc/models/server-error-exception.md) |

