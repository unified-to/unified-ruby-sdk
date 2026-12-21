# Keyword

## Overview

### Available Operations

* [create_ads_keyword](#create_ads_keyword) - Create a keyword
* [get_ads_keyword](#get_ads_keyword) - Retrieve a keyword
* [list_ads_keywords](#list_ads_keywords) - List all keywords
* [patch_ads_keyword](#patch_ads_keyword) - Update a keyword
* [remove_ads_keyword](#remove_ads_keyword) - Remove a keyword
* [update_ads_keyword](#update_ads_keyword) - Update a keyword

## create_ads_keyword

Creates a AdsKeyword. Provide the unified AdsKeyword fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsKeyword.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createAdsKeyword" method="post" path="/ads/{connection_id}/keyword" example="ads_keyword" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.keyword.create_ads_keyword(ads_keyword: Models::Shared::AdsKeyword.new(
  approval_status: Models::Shared::AdsKeywordApprovalStatus::APPROVED_LIMITED,
  bid_amount: 1.4_326_869_390_904_902,
  created_at: DateTime.iso8601('2019-02-09T06:31:13.682Z'),
  final_url: 'https://focused-utilization.info/',
  id: '10b20846-c019-49a5-99d8-c64f0a156153',
  is_negative: false,
  match_type: Models::Shared::AdsKeywordMatchType::PHRASE,
  metadata: [],
  quality_score: 10.0,
  status: Models::Shared::AdsKeywordStatus::PAUSED,
  text: 'trail running shoes',
  updated_at: DateTime.iso8601('2020-12-17T09:03:28.009Z')
), connection_id: '<id>')

unless res.ads_keyword.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ads_keyword`                                                                                                                                    | [Models::Shared::AdsKeyword](../../models/shared/adskeyword.md)                                                                                  | :heavy_check_mark:                                                                                                                               | A search keyword: a targeting entry ({ text, match_type }) or an ads_keyword object                                                              |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreateAdsKeywordQueryParamFields](../../models/operations/createadskeywordqueryparamfields.md)>                    | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreateAdsKeywordResponse)](../../models/operations/createadskeywordresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_ads_keyword

Retrieves a single AdsKeyword by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getAdsKeyword" method="get" path="/ads/{connection_id}/keyword/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.keyword.get_ads_keyword(connection_id: '<id>', id: '<id>')

unless res.ads_keyword.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Keyword                                                                                                                                |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetAdsKeywordQueryParamFields](../../models/operations/getadskeywordqueryparamfields.md)>                          | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetAdsKeywordResponse)](../../models/operations/getadskeywordresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_ads_keywords

Returns a list of AdsKeywords. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listAdsKeywords" method="get" path="/ads/{connection_id}/keyword" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListAdsKeywordsRequest.new(
  connection_id: '<id>'
)
res = s.keyword.list_ads_keywords(request: req)

unless res.ads_keywords.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `request`                                                                                       | [Models::Operations::ListAdsKeywordsRequest](../../models/operations/listadskeywordsrequest.md) | :heavy_check_mark:                                                                              | The request object to use for the request.                                                      |

### Response

**[T.nilable(Models::Operations::ListAdsKeywordsResponse)](../../models/operations/listadskeywordsresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_ads_keyword

Updates the AdsKeyword identified by `id`. Provide the unified AdsKeyword fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchAdsKeyword" method="patch" path="/ads/{connection_id}/keyword/{id}" example="ads_keyword" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchAdsKeywordRequest.new(
  ads_keyword_patch: Models::Shared::AdsKeywordPatch.new(
    approval_status: Models::Shared::AdsKeywordPatchApprovalStatus::APPROVED_LIMITED,
    bid_amount: 1.4_326_869_390_904_902,
    created_at: DateTime.iso8601('2019-02-09T06:31:13.682Z'),
    final_url: 'https://focused-utilization.info/',
    id: '1d3d2515-158d-4b69-998b-1ea701bec73d',
    is_negative: false,
    match_type: Models::Shared::AdsKeywordPatchMatchType::PHRASE,
    metadata: [],
    quality_score: 10.0,
    status: Models::Shared::AdsKeywordPatchStatus::PAUSED,
    text: 'trail running shoes',
    updated_at: DateTime.iso8601('2020-12-17T09:03:28.011Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.keyword.patch_ads_keyword(request: req)

unless res.ads_keyword.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `request`                                                                                       | [Models::Operations::PatchAdsKeywordRequest](../../models/operations/patchadskeywordrequest.md) | :heavy_check_mark:                                                                              | The request object to use for the request.                                                      |

### Response

**[T.nilable(Models::Operations::PatchAdsKeywordResponse)](../../models/operations/patchadskeywordresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## remove_ads_keyword

Deletes the AdsKeyword identified by `id`.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removeAdsKeyword" method="delete" path="/ads/{connection_id}/keyword/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.keyword.remove_ads_keyword(connection_id: '<id>', id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                                          | Required                                                                                                                                                                                                                                      | Description                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connection_id`                                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the connection                                                                                                                                                                                                                          |
| `id`                                                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the Keyword                                                                                                                                                                                                                             |
| `notify`                                                                                                                                                                                                                                      | *T.nilable(T::Boolean)*                                                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                            | Whether to notify the people or systems attached to this resource (e.g. a calendar event's attendees) about its deletion. Only applies where the integration supports it; ignored otherwise. When omitted, the integration's default applies. |

### Response

**[T.nilable(Models::Operations::RemoveAdsKeywordResponse)](../../models/operations/removeadskeywordresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_ads_keyword

Updates the AdsKeyword identified by `id`. Provide the unified AdsKeyword fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateAdsKeyword" method="put" path="/ads/{connection_id}/keyword/{id}" example="ads_keyword" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdateAdsKeywordRequest.new(
  ads_keyword: Models::Shared::AdsKeyword.new(
    approval_status: Models::Shared::AdsKeywordApprovalStatus::APPROVED_LIMITED,
    bid_amount: 1.4_326_869_390_904_902,
    created_at: DateTime.iso8601('2019-02-09T06:31:13.682Z'),
    final_url: 'https://focused-utilization.info/',
    id: 'a6a4d496-6500-40f9-82d1-2f66176ac922',
    is_negative: false,
    match_type: Models::Shared::AdsKeywordMatchType::PHRASE,
    metadata: [],
    quality_score: 10.0,
    status: Models::Shared::AdsKeywordStatus::PAUSED,
    text: 'trail running shoes',
    updated_at: DateTime.iso8601('2020-12-17T09:03:28.010Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.keyword.update_ads_keyword(request: req)

unless res.ads_keyword.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [Models::Operations::UpdateAdsKeywordRequest](../../models/operations/updateadskeywordrequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[T.nilable(Models::Operations::UpdateAdsKeywordResponse)](../../models/operations/updateadskeywordresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |