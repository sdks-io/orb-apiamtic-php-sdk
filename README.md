
# Getting Started with API Reference

## Introduction

Orb's API is built with the following principles in mind:

1. **Predictable developer experience**: Where applicable, the Orb API uses industry-standard patterns such as
   cursor-based pagination and standardized error output. To help with debugging in critical API
   actions, the API always strives to provide detailed and actionable error messages. Aliases
   such as external customer IDs aid in fast integration times.
2. **Reliably real time**: Orb's event-based APIs, such as event ingestion are designed to handle extremely high
   throughput and scale with concurrent load. Orb also provides a real-time event-level credits
   ledger and a highly performant webhooks architecture.
3. **Flexibility at the forefront**: Features like timezone localization and the ability to amend historical usage
   show the flexible nature of the platform.

You can download the latest OpenAPI spec [here](https://api.withorb.com/spec.json) - pass `?version=3.0` for an
OpenAPI 3.0-compatible spec.

## Install the Package

Run the following command to install the package and automatically add the dependency to your composer.json file:

```bash
composer require "orb-apimatic/orb-apiamtic-sdk:0.0.1"
```

Or add it to the composer.json file manually as given below:

```json
"require": {
    "orb-apimatic/orb-apiamtic-sdk": "0.0.1"
}
```

You can also view the package at:
https://packagist.org/packages/orb-apimatic/orb-apiamtic-sdk#0.0.1

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| timeout | `int` | Timeout for API calls in seconds.<br>*Default*: `0` |
| enableRetries | `bool` | Whether to enable retries and backoff feature.<br>*Default*: `false` |
| numberOfRetries | `int` | The number of retries to make.<br>*Default*: `0` |
| retryInterval | `float` | The retry time interval between the endpoint calls.<br>*Default*: `1` |
| backOffFactor | `float` | Exponential backoff factor to increase interval between retries.<br>*Default*: `2` |
| maximumRetryWaitTime | `int` | The maximum wait time in seconds for overall retrying requests.<br>*Default*: `0` |
| retryOnTimeout | `bool` | Whether to retry on request timeout.<br>*Default*: `true` |
| httpStatusCodesToRetry | `array` | Http status codes to retry against.<br>*Default*: `408, 413, 429, 500, 502, 503, 504, 521, 522, 524` |
| httpMethodsToRetry | `array` | Http methods to retry against.<br>*Default*: `'GET', 'PUT'` |
| loggingConfiguration | [`LoggingConfigurationBuilder`](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/logging-configuration-builder.md) | Represents the logging configurations for API calls |
| proxyConfiguration | [`ProxyConfigurationBuilder`](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/proxy-configuration-builder.md) | Represents the proxy configurations for API calls |
| bearerAuthCredentials | [`BearerAuthCredentials`](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

The API client can be initialized as follows:

```php
use ApiReferenceLib\Logging\LoggingConfigurationBuilder;
use ApiReferenceLib\Logging\RequestLoggingConfigurationBuilder;
use ApiReferenceLib\Logging\ResponseLoggingConfigurationBuilder;
use Psr\Log\LogLevel;
use ApiReferenceLib\Authentication\BearerAuthCredentialsBuilder;
use ApiReferenceLib\ApiReferenceClientBuilder;

$client = ApiReferenceClientBuilder::init()
    ->bearerAuthCredentials(
        BearerAuthCredentialsBuilder::init(
            'AccessToken'
        )
    )
    ->loggingConfiguration(
        LoggingConfigurationBuilder::init()
            ->level(LogLevel::INFO)
            ->requestConfiguration(RequestLoggingConfigurationBuilder::init()->body(true))
            ->responseConfiguration(ResponseLoggingConfigurationBuilder::init()->headers(true))
    )
    ->build();
```

## Authorization

This API uses the following authentication schemes.

* [`APIKeyAuth (OAuth 2 Bearer token)`](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md)

## List of APIs

* [Creditnote](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/controllers/creditnote.md)
* [Dimensional Price Group](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/controllers/dimensional-price-group.md)
* [Priceinterval](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/controllers/priceinterval.md)
* [Subscription Change](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/controllers/subscription-change.md)
* [Alert](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/controllers/alert.md)
* [Availability](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/controllers/availability.md)
* [Coupon](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/controllers/coupon.md)
* [Credit](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/controllers/credit.md)
* [Customer](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/controllers/customer.md)
* [Event](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/controllers/event.md)
* [Invoice](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/controllers/invoice.md)
* [Item](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/controllers/item.md)
* [License](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/controllers/license.md)
* [License Type](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/controllers/license-type.md)
* [Metric](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/controllers/metric.md)
* [Plan](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/controllers/plan.md)
* [Price](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/controllers/price.md)
* [Subscription](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/controllers/subscription.md)

## SDK Infrastructure

### Configuration

* [ProxyConfigurationBuilder](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/proxy-configuration-builder.md)
* [LoggingConfigurationBuilder](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/logging-configuration-builder.md)
* [RequestLoggingConfigurationBuilder](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/request-logging-configuration-builder.md)
* [ResponseLoggingConfigurationBuilder](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/response-logging-configuration-builder.md)

### HTTP

* [HttpRequest](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/sdks-io/orb-apiamtic-php-sdk/tree/0.0.1/doc/api-response.md)

