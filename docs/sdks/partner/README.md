# Partner

## Overview

### Available Operations

* [create_affiliate_partner](#create_affiliate_partner) - Create a partner
* [get_affiliate_partner](#get_affiliate_partner) - Retrieve a partner
* [list_affiliate_partners](#list_affiliate_partners) - List all partners
* [patch_affiliate_partner](#patch_affiliate_partner) - Update a partner
* [remove_affiliate_partner](#remove_affiliate_partner) - Remove a partner
* [update_affiliate_partner](#update_affiliate_partner) - Update a partner

## create_affiliate_partner

Creates a AffiliatePartner. Provide the unified AffiliatePartner fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AffiliatePartner.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createAffiliatePartner" method="post" path="/affiliate/{connection_id}/partner" example="affiliate_partner" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.partner.create_affiliate_partner(affiliate_partner: Models::Shared::AffiliatePartner.new(
  avatar_url: 'https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg',
  created_at: DateTime.iso8601('2020-05-07T10:20:02.883Z'),
  description: 'Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi.',
  has_collaborated: false,
  id: '70f1a191-c837-45eb-b16c-65b8997f2afa',
  metadata: [],
  metrics: [
    Models::Shared::AffiliateMetric.new(
      type: Models::Shared::AffiliateMetricType::FOLLOWERS,
      value: 1_077_486.0
    ),
    Models::Shared::AffiliateMetric.new(
      currency: 'USD',
      type: Models::Shared::AffiliateMetricType::REVENUE,
      value: 8212.79
    ),
    Models::Shared::AffiliateMetric.new(
      type: Models::Shared::AffiliateMetricType::UNITS_SOLD,
      value: 25_160.0
    ),
    Models::Shared::AffiliateMetric.new(
      type: Models::Shared::AffiliateMetricType::ENGAGEMENT_RATE,
      value: 13.37
    ),
  ],
  name: 'Harry Schumm',
  region: 'VN',
  updated_at: DateTime.iso8601('2024-09-05T12:16:13.455Z'),
  username: 'harry.grant'
), connection_id: '<id>')

unless res.affiliate_partner.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `affiliate_partner`                                                                                                                              | [Models::Shared::AffiliatePartner](../../models/shared/affiliatepartner.md)                                                                      | :heavy_check_mark:                                                                                                                               | An affiliate, creator or influencer who promotes products for commission                                                                         |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreateAffiliatePartnerQueryParamFields](../../models/operations/createaffiliatepartnerqueryparamfields.md)>        | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreateAffiliatePartnerResponse)](../../models/operations/createaffiliatepartnerresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_affiliate_partner

Retrieves a single AffiliatePartner by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getAffiliatePartner" method="get" path="/affiliate/{connection_id}/partner/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.partner.get_affiliate_partner(connection_id: '<id>', id: '<id>')

unless res.affiliate_partner.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Partner                                                                                                                                |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetAffiliatePartnerQueryParamFields](../../models/operations/getaffiliatepartnerqueryparamfields.md)>              | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetAffiliatePartnerResponse)](../../models/operations/getaffiliatepartnerresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_affiliate_partners

Returns a list of AffiliatePartners. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listAffiliatePartners" method="get" path="/affiliate/{connection_id}/partner" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListAffiliatePartnersRequest.new(
  connection_id: '<id>'
)
res = s.partner.list_affiliate_partners(request: req)

unless res.affiliate_partners.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                   | [Models::Operations::ListAffiliatePartnersRequest](../../models/operations/listaffiliatepartnersrequest.md) | :heavy_check_mark:                                                                                          | The request object to use for the request.                                                                  |

### Response

**[T.nilable(Models::Operations::ListAffiliatePartnersResponse)](../../models/operations/listaffiliatepartnersresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_affiliate_partner

Updates the AffiliatePartner identified by `id`. Provide the unified AffiliatePartner fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchAffiliatePartner" method="patch" path="/affiliate/{connection_id}/partner/{id}" example="affiliate_partner" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchAffiliatePartnerRequest.new(
  affiliate_partner: Models::Shared::AffiliatePartner.new(
    avatar_url: 'https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg',
    created_at: DateTime.iso8601('2020-05-07T10:20:02.883Z'),
    description: 'Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi.',
    has_collaborated: false,
    id: '3a0b5321-fa68-43fb-b107-799f21d9d895',
    metadata: [],
    metrics: [
      Models::Shared::AffiliateMetric.new(
        type: Models::Shared::AffiliateMetricType::FOLLOWERS,
        value: 1_077_486.0
      ),
      Models::Shared::AffiliateMetric.new(
        currency: 'USD',
        type: Models::Shared::AffiliateMetricType::REVENUE,
        value: 8212.79
      ),
      Models::Shared::AffiliateMetric.new(
        type: Models::Shared::AffiliateMetricType::UNITS_SOLD,
        value: 25_160.0
      ),
      Models::Shared::AffiliateMetric.new(
        type: Models::Shared::AffiliateMetricType::ENGAGEMENT_RATE,
        value: 13.37
      ),
    ],
    name: 'Harry Schumm',
    region: 'VN',
    updated_at: DateTime.iso8601('2024-09-05T12:16:13.458Z'),
    username: 'harry.grant'
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.partner.patch_affiliate_partner(request: req)

unless res.affiliate_partner.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                   | [Models::Operations::PatchAffiliatePartnerRequest](../../models/operations/patchaffiliatepartnerrequest.md) | :heavy_check_mark:                                                                                          | The request object to use for the request.                                                                  |

### Response

**[T.nilable(Models::Operations::PatchAffiliatePartnerResponse)](../../models/operations/patchaffiliatepartnerresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## remove_affiliate_partner

Deletes the AffiliatePartner identified by `id`.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removeAffiliatePartner" method="delete" path="/affiliate/{connection_id}/partner/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.partner.remove_affiliate_partner(connection_id: '<id>', id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                                          | Required                                                                                                                                                                                                                                      | Description                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connection_id`                                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the connection                                                                                                                                                                                                                          |
| `id`                                                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the Partner                                                                                                                                                                                                                             |
| `notify`                                                                                                                                                                                                                                      | *T.nilable(T::Boolean)*                                                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                            | Whether to notify the people or systems attached to this resource (e.g. a calendar event's attendees) about its deletion. Only applies where the integration supports it; ignored otherwise. When omitted, the integration's default applies. |

### Response

**[T.nilable(Models::Operations::RemoveAffiliatePartnerResponse)](../../models/operations/removeaffiliatepartnerresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_affiliate_partner

Updates the AffiliatePartner identified by `id`. Provide the unified AffiliatePartner fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateAffiliatePartner" method="put" path="/affiliate/{connection_id}/partner/{id}" example="affiliate_partner" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdateAffiliatePartnerRequest.new(
  affiliate_partner: Models::Shared::AffiliatePartner.new(
    avatar_url: 'https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg',
    created_at: DateTime.iso8601('2020-05-07T10:20:02.883Z'),
    description: 'Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi.',
    has_collaborated: false,
    id: '3a0b5321-fa68-43fb-b107-799f21d9d895',
    metadata: [],
    metrics: [
      Models::Shared::AffiliateMetric.new(
        type: Models::Shared::AffiliateMetricType::FOLLOWERS,
        value: 1_077_486.0
      ),
      Models::Shared::AffiliateMetric.new(
        currency: 'USD',
        type: Models::Shared::AffiliateMetricType::REVENUE,
        value: 8212.79
      ),
      Models::Shared::AffiliateMetric.new(
        type: Models::Shared::AffiliateMetricType::UNITS_SOLD,
        value: 25_160.0
      ),
      Models::Shared::AffiliateMetric.new(
        type: Models::Shared::AffiliateMetricType::ENGAGEMENT_RATE,
        value: 13.37
      ),
    ],
    name: 'Harry Schumm',
    region: 'VN',
    updated_at: DateTime.iso8601('2024-09-05T12:16:13.458Z'),
    username: 'harry.grant'
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.partner.update_affiliate_partner(request: req)

unless res.affiliate_partner.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                     | Type                                                                                                          | Required                                                                                                      | Description                                                                                                   |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                     | [Models::Operations::UpdateAffiliatePartnerRequest](../../models/operations/updateaffiliatepartnerrequest.md) | :heavy_check_mark:                                                                                            | The request object to use for the request.                                                                    |

### Response

**[T.nilable(Models::Operations::UpdateAffiliatePartnerResponse)](../../models/operations/updateaffiliatepartnerresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |