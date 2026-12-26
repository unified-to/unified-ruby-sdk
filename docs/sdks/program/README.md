# Program

## Overview

### Available Operations

* [create_affiliate_program](#create_affiliate_program) - Create a program
* [get_affiliate_program](#get_affiliate_program) - Retrieve a program
* [list_affiliate_programs](#list_affiliate_programs) - List all programs
* [patch_affiliate_program](#patch_affiliate_program) - Update a program
* [remove_affiliate_program](#remove_affiliate_program) - Remove a program
* [update_affiliate_program](#update_affiliate_program) - Update a program

## create_affiliate_program

Creates a AffiliateProgram. Provide the unified AffiliateProgram fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AffiliateProgram.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createAffiliateProgram" method="post" path="/affiliate/{connection_id}/program" example="affiliate_program" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.program.create_affiliate_program(affiliate_program: Models::Shared::AffiliateProgram.new(
  commission_rate: 23.1,
  created_at: DateTime.iso8601('2022-01-28T02:01:16.336Z'),
  description: 'Summopere acervus triumphus est necessitatibus.',
  end_at: DateTime.iso8601('2025-04-03T02:45:18.058Z'),
  has_free_sample: true,
  id: '282b7ad0-5d8e-4c25-b2a1-6123baa9b2a4',
  item_ids: [],
  metadata: [],
  metrics: [
    Models::Shared::AffiliateMetric.new(
      type: Models::Shared::AffiliateMetricType::INVITED_PARTNERS,
      value: 0.0
    ),
    Models::Shared::AffiliateMetric.new(
      type: Models::Shared::AffiliateMetricType::PRODUCTS,
      value: 0.0
    ),
  ],
  name: 'Handcrafted Baby collaboration',
  partner_ids: [],
  start_at: DateTime.iso8601('2025-03-15T06:18:12.925Z'),
  status: Models::Shared::AffiliateProgramStatus::ACTIVE,
  type: Models::Shared::AffiliateProgramType::OTHER,
  updated_at: DateTime.iso8601('2026-08-05T11:32:19.565Z')
), connection_id: '<id>')

unless res.affiliate_program.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `affiliate_program`                                                                                                                              | [Models::Shared::AffiliateProgram](../../models/shared/affiliateprogram.md)                                                                      | :heavy_check_mark:                                                                                                                               | An affiliate program or collaboration that sets the commission partners earn on products                                                         |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreateAffiliateProgramQueryParamFields](../../models/operations/createaffiliateprogramqueryparamfields.md)>        | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreateAffiliateProgramResponse)](../../models/operations/createaffiliateprogramresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_affiliate_program

Retrieves a single AffiliateProgram by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getAffiliateProgram" method="get" path="/affiliate/{connection_id}/program/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.program.get_affiliate_program(connection_id: '<id>', id: '<id>')

unless res.affiliate_program.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Program                                                                                                                                |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetAffiliateProgramQueryParamFields](../../models/operations/getaffiliateprogramqueryparamfields.md)>              | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetAffiliateProgramResponse)](../../models/operations/getaffiliateprogramresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_affiliate_programs

Returns a list of AffiliatePrograms. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listAffiliatePrograms" method="get" path="/affiliate/{connection_id}/program" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListAffiliateProgramsRequest.new(
  connection_id: '<id>'
)
res = s.program.list_affiliate_programs(request: req)

unless res.affiliate_programs.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                   | [Models::Operations::ListAffiliateProgramsRequest](../../models/operations/listaffiliateprogramsrequest.md) | :heavy_check_mark:                                                                                          | The request object to use for the request.                                                                  |

### Response

**[T.nilable(Models::Operations::ListAffiliateProgramsResponse)](../../models/operations/listaffiliateprogramsresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_affiliate_program

Updates the AffiliateProgram identified by `id`. Provide the unified AffiliateProgram fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchAffiliateProgram" method="patch" path="/affiliate/{connection_id}/program/{id}" example="affiliate_program" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchAffiliateProgramRequest.new(
  affiliate_program: Models::Shared::AffiliateProgram.new(
    commission_rate: 23.1,
    created_at: DateTime.iso8601('2022-01-28T02:01:16.336Z'),
    description: 'Summopere acervus triumphus est necessitatibus.',
    end_at: DateTime.iso8601('2025-04-03T02:45:18.061Z'),
    has_free_sample: true,
    id: '6d1d25bf-1b93-4be8-9cb5-d56189f386d7',
    item_ids: [],
    metadata: [],
    metrics: [
      Models::Shared::AffiliateMetric.new(
        type: Models::Shared::AffiliateMetricType::INVITED_PARTNERS,
        value: 0.0
      ),
      Models::Shared::AffiliateMetric.new(
        type: Models::Shared::AffiliateMetricType::PRODUCTS,
        value: 0.0
      ),
    ],
    name: 'Handcrafted Baby collaboration',
    partner_ids: [],
    start_at: DateTime.iso8601('2025-03-15T06:18:12.928Z'),
    status: Models::Shared::AffiliateProgramStatus::ACTIVE,
    type: Models::Shared::AffiliateProgramType::OTHER,
    updated_at: DateTime.iso8601('2026-08-05T11:32:19.571Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.program.patch_affiliate_program(request: req)

unless res.affiliate_program.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                   | [Models::Operations::PatchAffiliateProgramRequest](../../models/operations/patchaffiliateprogramrequest.md) | :heavy_check_mark:                                                                                          | The request object to use for the request.                                                                  |

### Response

**[T.nilable(Models::Operations::PatchAffiliateProgramResponse)](../../models/operations/patchaffiliateprogramresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## remove_affiliate_program

Deletes the AffiliateProgram identified by `id`.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removeAffiliateProgram" method="delete" path="/affiliate/{connection_id}/program/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.program.remove_affiliate_program(connection_id: '<id>', id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                                          | Required                                                                                                                                                                                                                                      | Description                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connection_id`                                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the connection                                                                                                                                                                                                                          |
| `id`                                                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the Program                                                                                                                                                                                                                             |
| `notify`                                                                                                                                                                                                                                      | *T.nilable(T::Boolean)*                                                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                            | Whether to notify the people or systems attached to this resource (e.g. a calendar event's attendees) about its deletion. Only applies where the integration supports it; ignored otherwise. When omitted, the integration's default applies. |

### Response

**[T.nilable(Models::Operations::RemoveAffiliateProgramResponse)](../../models/operations/removeaffiliateprogramresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_affiliate_program

Updates the AffiliateProgram identified by `id`. Provide the unified AffiliateProgram fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateAffiliateProgram" method="put" path="/affiliate/{connection_id}/program/{id}" example="affiliate_program" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdateAffiliateProgramRequest.new(
  affiliate_program: Models::Shared::AffiliateProgram.new(
    commission_rate: 23.1,
    created_at: DateTime.iso8601('2022-01-28T02:01:16.336Z'),
    description: 'Summopere acervus triumphus est necessitatibus.',
    end_at: DateTime.iso8601('2025-04-03T02:45:18.061Z'),
    has_free_sample: true,
    id: '6d1d25bf-1b93-4be8-9cb5-d56189f386d7',
    item_ids: [],
    metadata: [],
    metrics: [
      Models::Shared::AffiliateMetric.new(
        type: Models::Shared::AffiliateMetricType::INVITED_PARTNERS,
        value: 0.0
      ),
      Models::Shared::AffiliateMetric.new(
        type: Models::Shared::AffiliateMetricType::PRODUCTS,
        value: 0.0
      ),
    ],
    name: 'Handcrafted Baby collaboration',
    partner_ids: [],
    start_at: DateTime.iso8601('2025-03-15T06:18:12.928Z'),
    status: Models::Shared::AffiliateProgramStatus::ACTIVE,
    type: Models::Shared::AffiliateProgramType::OTHER,
    updated_at: DateTime.iso8601('2026-08-05T11:32:19.571Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.program.update_affiliate_program(request: req)

unless res.affiliate_program.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                     | Type                                                                                                          | Required                                                                                                      | Description                                                                                                   |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                     | [Models::Operations::UpdateAffiliateProgramRequest](../../models/operations/updateaffiliateprogramrequest.md) | :heavy_check_mark:                                                                                            | The request object to use for the request.                                                                    |

### Response

**[T.nilable(Models::Operations::UpdateAffiliateProgramResponse)](../../models/operations/updateaffiliateprogramresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |