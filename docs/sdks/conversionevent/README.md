# Conversionevent

## Overview

### Available Operations

* [create_ads_conversionevent](#create_ads_conversionevent) - Create a conversionevent

## create_ads_conversionevent

Creates a AdsConversionevent. Provide the unified AdsConversionevent fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsConversionevent.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createAdsConversionevent" method="post" path="/ads/{connection_id}/conversionevent" example="ads_conversionevent" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.conversionevent.create_ads_conversionevent(ads_conversionevent: Models::Shared::AdsConversionevent.new(
  ad_user_data_consent: Models::Shared::AdsConversioneventAdUserDataConsent::GRANTED,
  category: Models::Shared::AdsConversioneventCategory::PURCHASE,
  click_identifier: 'zP0SnlEAm31SxzqDwKN64seOZNbVauqmHxJ92aed',
  click_identifier_type: Models::Shared::ClickIdentifierType::GCLID,
  created_at: DateTime.iso8601('2022-10-25T23:05:38.574Z'),
  currency: 'USD',
  emails: [
    'Giuseppe71@gmail.com',
  ],
  event_identifier: '43af85e4-db0e-4351-968f-8df92f480f7e',
  id: '699e6693-ed69-47eb-a436-5abe01f7f365',
  items: [
    Models::Shared::AdsConversioneventItem.new(
      identifier: 'uVc1e9Ay',
      price_amount: 59.20_555_452_397_093,
      quantity: 1.0
    ),
  ],
  metadata: [],
  occurred_at: DateTime.iso8601('2022-10-25T23:05:38.574Z'),
  order_identifier: 'mkjGTPiZL0HX',
  source: Models::Shared::Source::WEBSITE,
  source_url: 'https://circular-mixture.name/',
  type: Models::Shared::AdsConversioneventType::CONVERSION,
  updated_at: DateTime.iso8601('2024-10-19T10:25:40.483Z'),
  user_agent: 'Mozilla/5.0 (compatible; MSIE 8.0; Windows NT 5.1; Trident/4.0)',
  value_amount: 23.588_218_060_322_106
), connection_id: '<id>')

unless res.ads_conversionevent.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ads_conversionevent`                                                                                                                            | [Models::Shared::AdsConversionevent](../../models/shared/adsconversionevent.md)                                                                  | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreateAdsConversioneventQueryParamFields](../../models/operations/createadsconversioneventqueryparamfields.md)>    | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreateAdsConversioneventResponse)](../../models/operations/createadsconversioneventresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |