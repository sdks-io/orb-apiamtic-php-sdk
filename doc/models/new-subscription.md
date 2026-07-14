
# New Subscription

## Structure

`NewSubscription`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `usageCustomerIds` | `?(string[])` | Optional | A list of customer IDs whose usage events will be aggregated and billed under this subscription. By default, a subscription only considers usage events associated with its attached customer's customer_id. When usage_customer_ids is provided, the subscription includes usage events from the specified customers only. Provided usage_customer_ids must be either the customer for this subscription itself, or any of that customer's children. | getUsageCustomerIds(): ?array | setUsageCustomerIds(?array usageCustomerIds): void |
| `filter` | `?string` | Optional | An additional filter to apply to usage queries. This filter must be expressed as a boolean [computed property](/extensibility/advanced-metrics#computed-properties). If null, usage queries will not include any additional filter. | getFilter(): ?string | setFilter(?string filter): void |
| `metadata` | `?array<string,string>` | Optional | User-specified key/value pairs for the resource. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): ?array | setMetadata(?array metadata): void |
| `planId` | `?string` | Optional | The plan that the given subscription should be switched to. Note that either this property or `external_plan_id` must be specified. | getPlanId(): ?string | setPlanId(?string planId): void |
| `externalPlanId` | `?string` | Optional | The external_plan_id of the plan that the given subscription should be switched to. Note that either this property or `plan_id` must be specified. | getExternalPlanId(): ?string | setExternalPlanId(?string externalPlanId): void |
| `priceOverrides` | `?(array[])` | Optional | Optionally provide a list of overrides for prices on the plan | getPriceOverrides(): ?array | setPriceOverrides(?array priceOverrides): void |
| `perCreditOverageAmount` | `?float` | Optional | - | getPerCreditOverageAmount(): ?float | setPerCreditOverageAmount(?float perCreditOverageAmount): void |
| `creditsOverageRate` | `?float` | Optional | - | getCreditsOverageRate(): ?float | setCreditsOverageRate(?float creditsOverageRate): void |
| `trialDurationDays` | `?int` | Optional | The duration of the trial period in days. If not provided, this defaults to the value specified in the plan. If `0` is provided, the trial on the plan will be skipped.<br><br>**Constraints**: `>= 0`, `< 1000000` | getTrialDurationDays(): ?int | setTrialDurationDays(?int trialDurationDays): void |
| `netTerms` | `?int` | Optional | The net terms determines the difference between the invoice date and the issue date for the invoice. If you intend the invoice to be due on issue, set this to 0. If not provided, this defaults to the value specified in the plan. | getNetTerms(): ?int | setNetTerms(?int netTerms): void |
| `autoCollection` | `?bool` | Optional | Determines whether issued invoices for this subscription will automatically be charged with the saved payment method on the due date. If not specified, this defaults to the behavior configured for this customer. | getAutoCollection(): ?bool | setAutoCollection(?bool autoCollection): void |
| `autoIssuance` | `?bool` | Optional | Used to determine if invoices for this subscription will be automatically issued. If true, invoices will be automatically issued. If false, invoices will require manual approval. If `null` is specified, this defaults to the behavior configured for this customer. | getAutoIssuance(): ?bool | setAutoIssuance(?bool autoIssuance): void |
| `defaultInvoiceMemo` | `?string` | Optional | Determines the default memo on this subscription's invoices. Note that if this is not provided, it is determined by the plan configuration. | getDefaultInvoiceMemo(): ?string | setDefaultInvoiceMemo(?string defaultInvoiceMemo): void |
| `couponRedemptionCode` | `?string` | Optional | Redemption code to be used for this subscription. If the coupon cannot be found by its redemption code, or cannot be redeemed, an error response will be returned and the subscription creation or plan change will not be scheduled. | getCouponRedemptionCode(): ?string | setCouponRedemptionCode(?string couponRedemptionCode): void |
| `invoicingThreshold` | `?string` | Optional | When this subscription's accrued usage reaches this threshold, an invoice will be issued for the subscription. If not specified, invoices will only be issued at the end of the billing period. | getInvoicingThreshold(): ?string | setInvoicingThreshold(?string invoicingThreshold): void |
| `initialPhaseOrder` | `?int` | Optional | The phase of the plan to start with | getInitialPhaseOrder(): ?int | setInitialPhaseOrder(?int initialPhaseOrder): void |
| `addPrices` | [`?(AddSubscriptionPriceParams[])`](../../doc/models/add-subscription-price-params.md) | Optional | Additional prices to be added to the subscription. (Only available for accounts that have migrated off of legacy subscription overrides) | getAddPrices(): ?array | setAddPrices(?array addPrices): void |
| `removePrices` | [`?(RemoveSubscriptionPriceParams[])`](../../doc/models/remove-subscription-price-params.md) | Optional | Plan prices to be removed from the subscription. (Only available for accounts that have migrated off of legacy subscription overrides) | getRemovePrices(): ?array | setRemovePrices(?array removePrices): void |
| `replacePrices` | [`?(ReplaceSubscriptionPriceParams[])`](../../doc/models/replace-subscription-price-params.md) | Optional | Plan prices to be replaced with additional prices on the subscription. (Only available for accounts that have migrated off of legacy subscription overrides) | getReplacePrices(): ?array | setReplacePrices(?array replacePrices): void |
| `addAdjustments` | [`?(AddSubscriptionAdjustmentParams[])`](../../doc/models/add-subscription-adjustment-params.md) | Optional | Additional adjustments to be added to the subscription. (Only available for accounts that have migrated off of legacy subscription overrides) | getAddAdjustments(): ?array | setAddAdjustments(?array addAdjustments): void |
| `removeAdjustments` | [`?(RemoveSubscriptionAdjustmentParams[])`](../../doc/models/remove-subscription-adjustment-params.md) | Optional | Plan adjustments to be removed from the subscription. (Only available for accounts that have migrated off of legacy subscription overrides) | getRemoveAdjustments(): ?array | setRemoveAdjustments(?array removeAdjustments): void |
| `replaceAdjustments` | [`?(ReplaceSubscriptionAdjustmentParams[])`](../../doc/models/replace-subscription-adjustment-params.md) | Optional | Plan adjustments to be replaced with additional adjustments on the subscription. (Only available for accounts that have migrated off of legacy subscription overrides) | getReplaceAdjustments(): ?array | setReplaceAdjustments(?array replaceAdjustments): void |
| `customerId` | `?string` | Optional | - | getCustomerId(): ?string | setCustomerId(?string customerId): void |
| `externalCustomerId` | `?string` | Optional | - | getExternalCustomerId(): ?string | setExternalCustomerId(?string externalCustomerId): void |
| `currency` | `?string` | Optional | The currency to use for the subscription. If not specified, the invoicing currency for the plan will be used. | getCurrency(): ?string | setCurrency(?string currency): void |
| `name` | `?string` | Optional | The name to use for the subscription. If not specified, the plan name will be used. | getName(): ?string | setName(?string name): void |
| `startDate` | `?DateTime` | Optional | - | getStartDate(): ?\DateTime | setStartDate(?\DateTime startDate): void |
| `endDate` | `?DateTime` | Optional | - | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `planVersionNumber` | `?int` | Optional | Specifies which version of the plan to subscribe to. If null, the default version will be used. | getPlanVersionNumber(): ?int | setPlanVersionNumber(?int planVersionNumber): void |
| `externalMarketplace` | [`?string(ExternalMarketplace)`](../../doc/models/external-marketplace.md) | Optional | - | getExternalMarketplace(): ?string | setExternalMarketplace(?string externalMarketplace): void |
| `externalMarketplaceReportingId` | `?string` | Optional | - | getExternalMarketplaceReportingId(): ?string | setExternalMarketplaceReportingId(?string externalMarketplaceReportingId): void |
| `awsRegion` | `?string` | Optional | - | getAwsRegion(): ?string | setAwsRegion(?string awsRegion): void |
| `alignBillingWithSubscriptionStartDate` | `?bool` | Optional | **Default**: `false` | getAlignBillingWithSubscriptionStartDate(): ?bool | setAlignBillingWithSubscriptionStartDate(?bool alignBillingWithSubscriptionStartDate): void |
| `billingCycleAnchorConfiguration` | [`?BillingCycleAnchorConfiguration`](../../doc/models/billing-cycle-anchor-configuration.md) | Optional | - | getBillingCycleAnchorConfiguration(): ?BillingCycleAnchorConfiguration | setBillingCycleAnchorConfiguration(?BillingCycleAnchorConfiguration billingCycleAnchorConfiguration): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewSubscriptionBuilder;

$newSubscription = NewSubscriptionBuilder::init()
    ->usageCustomerIds(
        [
            'usage_customer_ids2'
        ]
    )
    ->filter('my_property > 100 AND my_other_property = \'bar\'')
    ->metadata(
        [
            'key0' => 'metadata9',
            'key1' => 'metadata0'
        ]
    )
    ->planId('ZMwNQefe7J3ecf7W')
    ->externalPlanId('ZMwNQefe7J3ecf7W')
    ->invoicingThreshold('10.00')
    ->initialPhaseOrder(2)
    ->alignBillingWithSubscriptionStartDate(false)
    ->build();
```

