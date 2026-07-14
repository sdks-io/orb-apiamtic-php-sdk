
# Client Class Documentation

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
| loggingConfiguration | [`LoggingConfigurationBuilder`](../doc/logging-configuration-builder.md) | Represents the logging configurations for API calls |
| proxyConfiguration | [`ProxyConfigurationBuilder`](../doc/proxy-configuration-builder.md) | Represents the proxy configurations for API calls |
| bearerAuthCredentials | [`BearerAuthCredentials`](auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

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

## API Reference Client

The gateway for the SDK. This class acts as a factory for the Apis and also holds the configuration of the SDK.

## Apis

| Name | Description |
|  --- | --- |
| getAlertApi() | Gets AlertApi |
| getAvailabilityApi() | Gets AvailabilityApi |
| getCouponApi() | Gets CouponApi |
| getCreditApi() | Gets CreditApi |
| getCreditNoteApi() | Gets CreditNoteApi |
| getCustomerApi() | Gets CustomerApi |
| getDimensionalPriceGroupApi() | Gets DimensionalPriceGroupApi |
| getEventApi() | Gets EventApi |
| getInvoiceApi() | Gets InvoiceApi |
| getItemApi() | Gets ItemApi |
| getLicenseApi() | Gets LicenseApi |
| getLicenseTypeApi() | Gets LicenseTypeApi |
| getMetricApi() | Gets MetricApi |
| getPlanApi() | Gets PlanApi |
| getPriceApi() | Gets PriceApi |
| getPriceIntervalApi() | Gets PriceIntervalApi |
| getSubscriptionApi() | Gets SubscriptionApi |
| getSubscriptionChangeApi() | Gets SubscriptionChangeApi |

