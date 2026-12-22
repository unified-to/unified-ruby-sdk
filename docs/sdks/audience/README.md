# Audience

## Overview

### Available Operations

* [create_ads_audience](#create_ads_audience) - Create an audience
* [get_ads_audience](#get_ads_audience) - Retrieve an audience
* [list_ads_audiences](#list_ads_audiences) - List all audiences
* [patch_ads_audience](#patch_ads_audience) - Update an audience
* [remove_ads_audience](#remove_ads_audience) - Remove an audience
* [update_ads_audience](#update_ads_audience) - Update an audience

## create_ads_audience

Creates a AdsAudience. Provide the unified AdsAudience fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsAudience.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createAdsAudience" method="post" path="/ads/{connection_id}/audience" example="ads_audience" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.audience.create_ads_audience(ads_audience: Models::Shared::AdsAudience.new(
  created_at: DateTime.iso8601('2023-11-10T10:18:59.315Z'),
  id: 'b6fffa45-97e9-4d15-8278-b9c1c02952f2',
  is_read_only: false,
  match_rate_percent: 32.0,
  membership_duration_days: 30.0,
  metadata: [],
  name: 'Customers',
  size: 352_652.0,
  status: Models::Shared::AdsAudienceStatus::ACTIVE,
  type: Models::Shared::AdsAudienceType::LOOKALIKE,
  updated_at: DateTime.iso8601('2024-09-21T16:56:33.488Z')
), connection_id: '<id>')

unless res.ads_audience.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ads_audience`                                                                                                                                   | [Models::Shared::AdsAudience](../../models/shared/adsaudience.md)                                                                                | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreateAdsAudienceQueryParamFields](../../models/operations/createadsaudiencequeryparamfields.md)>                  | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreateAdsAudienceResponse)](../../models/operations/createadsaudienceresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_ads_audience

Retrieves a single AdsAudience by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getAdsAudience" method="get" path="/ads/{connection_id}/audience/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.audience.get_ads_audience(connection_id: '<id>', id: '<id>')

unless res.ads_audience.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Audience                                                                                                                               |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetAdsAudienceQueryParamFields](../../models/operations/getadsaudiencequeryparamfields.md)>                        | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetAdsAudienceResponse)](../../models/operations/getadsaudienceresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_ads_audiences

Returns a list of AdsAudiences. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listAdsAudiences" method="get" path="/ads/{connection_id}/audience" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListAdsAudiencesRequest.new(
  connection_id: '<id>'
)
res = s.audience.list_ads_audiences(request: req)

unless res.ads_audiences.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [Models::Operations::ListAdsAudiencesRequest](../../models/operations/listadsaudiencesrequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[T.nilable(Models::Operations::ListAdsAudiencesResponse)](../../models/operations/listadsaudiencesresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_ads_audience

Updates the AdsAudience identified by `id`. Provide the unified AdsAudience fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchAdsAudience" method="patch" path="/ads/{connection_id}/audience/{id}" example="ads_audience" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchAdsAudienceRequest.new(
  ads_audience: Models::Shared::AdsAudience.new(
    created_at: DateTime.iso8601('2023-11-10T10:18:59.315Z'),
    id: '9185b079-c0e4-4d63-9006-954f6def2919',
    is_read_only: false,
    match_rate_percent: 32.0,
    membership_duration_days: 30.0,
    metadata: [],
    name: 'Customers',
    size: 352_652.0,
    status: Models::Shared::AdsAudienceStatus::ACTIVE,
    type: Models::Shared::AdsAudienceType::LOOKALIKE,
    updated_at: DateTime.iso8601('2024-09-21T16:56:33.501Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.audience.patch_ads_audience(request: req)

unless res.ads_audience.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [Models::Operations::PatchAdsAudienceRequest](../../models/operations/patchadsaudiencerequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[T.nilable(Models::Operations::PatchAdsAudienceResponse)](../../models/operations/patchadsaudienceresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## remove_ads_audience

Deletes the AdsAudience identified by `id`.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removeAdsAudience" method="delete" path="/ads/{connection_id}/audience/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.audience.remove_ads_audience(connection_id: '<id>', id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                                          | Required                                                                                                                                                                                                                                      | Description                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connection_id`                                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the connection                                                                                                                                                                                                                          |
| `id`                                                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the Audience                                                                                                                                                                                                                            |
| `notify`                                                                                                                                                                                                                                      | *T.nilable(T::Boolean)*                                                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                            | Whether to notify the people or systems attached to this resource (e.g. a calendar event's attendees) about its deletion. Only applies where the integration supports it; ignored otherwise. When omitted, the integration's default applies. |

### Response

**[T.nilable(Models::Operations::RemoveAdsAudienceResponse)](../../models/operations/removeadsaudienceresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_ads_audience

Updates the AdsAudience identified by `id`. Provide the unified AdsAudience fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateAdsAudience" method="put" path="/ads/{connection_id}/audience/{id}" example="ads_audience" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdateAdsAudienceRequest.new(
  ads_audience: Models::Shared::AdsAudience.new(
    created_at: DateTime.iso8601('2023-11-10T10:18:59.315Z'),
    id: '9185b079-c0e4-4d63-9006-954f6def2919',
    is_read_only: false,
    match_rate_percent: 32.0,
    membership_duration_days: 30.0,
    metadata: [],
    name: 'Customers',
    size: 352_652.0,
    status: Models::Shared::AdsAudienceStatus::ACTIVE,
    type: Models::Shared::AdsAudienceType::LOOKALIKE,
    updated_at: DateTime.iso8601('2024-09-21T16:56:33.501Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.audience.update_ads_audience(request: req)

unless res.ads_audience.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                           | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `request`                                                                                           | [Models::Operations::UpdateAdsAudienceRequest](../../models/operations/updateadsaudiencerequest.md) | :heavy_check_mark:                                                                                  | The request object to use for the request.                                                          |

### Response

**[T.nilable(Models::Operations::UpdateAdsAudienceResponse)](../../models/operations/updateadsaudienceresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |