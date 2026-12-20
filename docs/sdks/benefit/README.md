# Benefit

## Overview

### Available Operations

* [create_hris_benefit](#create_hris_benefit) - Create a benefit
* [get_hris_benefit](#get_hris_benefit) - Retrieve a benefit
* [list_hris_benefits](#list_hris_benefits) - List all benefits
* [patch_hris_benefit](#patch_hris_benefit) - Update a benefit
* [remove_hris_benefit](#remove_hris_benefit) - Remove a benefit
* [update_hris_benefit](#update_hris_benefit) - Update a benefit

## create_hris_benefit

Creates a HrisBenefit. Provide the unified HrisBenefit fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created HrisBenefit.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createHrisBenefit" method="post" path="/hris/{connection_id}/benefit" example="hris_benefit" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.benefit.create_hris_benefit(hris_benefit: Models::Shared::HrisBenefit.new(
  code: 'FZL1QZ',
  coverage_level: Models::Shared::CoverageLevel::EMPLOYEE_SPOUSE,
  created_at: DateTime.iso8601('2020-06-11T01:24:05.654Z'),
  currency: 'GBP',
  description: 'Cupressus blanditiis supellex adhaero.',
  employer_contribution_amount: 185_006.0,
  employer_contribution_max_amount: 179_093.0,
  employer_contribution_type: Models::Shared::EmployerContributionType::PERCENTAGE,
  frequency: Models::Shared::HrisBenefitFrequency::MONTH,
  id: 'fe99e4ae-96aa-4cf7-89f9-06201a55ef78',
  is_active: false,
  metadata: [],
  name: 'Unbranded Wooden Keyboard',
  tax: Models::Shared::Tax::PRE_TAX,
  type: Models::Shared::HrisBenefitType::EMPLOYER_TAX_CONTRIBUTION,
  updated_at: DateTime.iso8601('2025-08-10T09:47:16.120Z')
), connection_id: '<id>')

unless res.hris_benefit.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `hris_benefit`                                                                                                                                   | [Models::Shared::HrisBenefit](../../models/shared/hrisbenefit.md)                                                                                | :heavy_check_mark:                                                                                                                               | Company-wide benefit plans available to employees.                                                                                               |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreateHrisBenefitQueryParamFields](../../models/operations/createhrisbenefitqueryparamfields.md)>                  | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreateHrisBenefitResponse)](../../models/operations/createhrisbenefitresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_hris_benefit

Retrieves a single HrisBenefit by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getHrisBenefit" method="get" path="/hris/{connection_id}/benefit/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.benefit.get_hris_benefit(connection_id: '<id>', id: '<id>')

unless res.hris_benefit.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Benefit                                                                                                                                |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetHrisBenefitQueryParamFields](../../models/operations/gethrisbenefitqueryparamfields.md)>                        | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetHrisBenefitResponse)](../../models/operations/gethrisbenefitresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_hris_benefits

Returns a list of HrisBenefits. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listHrisBenefits" method="get" path="/hris/{connection_id}/benefit" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListHrisBenefitsRequest.new(
  connection_id: '<id>'
)
res = s.benefit.list_hris_benefits(request: req)

unless res.hris_benefits.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [Models::Operations::ListHrisBenefitsRequest](../../models/operations/listhrisbenefitsrequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[T.nilable(Models::Operations::ListHrisBenefitsResponse)](../../models/operations/listhrisbenefitsresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_hris_benefit

Updates the HrisBenefit identified by `id`. Provide the unified HrisBenefit fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchHrisBenefit" method="patch" path="/hris/{connection_id}/benefit/{id}" example="hris_benefit" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchHrisBenefitRequest.new(
  hris_benefit: Models::Shared::HrisBenefit.new(
    code: 'FZL1QZ',
    coverage_level: Models::Shared::CoverageLevel::EMPLOYEE_SPOUSE,
    created_at: DateTime.iso8601('2020-06-11T01:24:05.654Z'),
    currency: 'GBP',
    description: 'Cupressus blanditiis supellex adhaero.',
    employer_contribution_amount: 185_006.0,
    employer_contribution_max_amount: 179_093.0,
    employer_contribution_type: Models::Shared::EmployerContributionType::PERCENTAGE,
    frequency: Models::Shared::HrisBenefitFrequency::MONTH,
    id: 'edbb9076-4378-442b-bb3a-d99e5f78e259',
    is_active: false,
    metadata: [],
    name: 'Unbranded Wooden Keyboard',
    tax: Models::Shared::Tax::PRE_TAX,
    type: Models::Shared::HrisBenefitType::EMPLOYER_TAX_CONTRIBUTION,
    updated_at: DateTime.iso8601('2025-08-10T09:47:16.128Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.benefit.patch_hris_benefit(request: req)

unless res.hris_benefit.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [Models::Operations::PatchHrisBenefitRequest](../../models/operations/patchhrisbenefitrequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[T.nilable(Models::Operations::PatchHrisBenefitResponse)](../../models/operations/patchhrisbenefitresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## remove_hris_benefit

Deletes the HrisBenefit identified by `id`.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removeHrisBenefit" method="delete" path="/hris/{connection_id}/benefit/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.benefit.remove_hris_benefit(connection_id: '<id>', id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                                          | Required                                                                                                                                                                                                                                      | Description                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connection_id`                                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the connection                                                                                                                                                                                                                          |
| `id`                                                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the Benefit                                                                                                                                                                                                                             |
| `notify`                                                                                                                                                                                                                                      | *T.nilable(T::Boolean)*                                                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                            | Whether to notify the people or systems attached to this resource (e.g. a calendar event's attendees) about its deletion. Only applies where the integration supports it; ignored otherwise. When omitted, the integration's default applies. |

### Response

**[T.nilable(Models::Operations::RemoveHrisBenefitResponse)](../../models/operations/removehrisbenefitresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_hris_benefit

Updates the HrisBenefit identified by `id`. Provide the unified HrisBenefit fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateHrisBenefit" method="put" path="/hris/{connection_id}/benefit/{id}" example="hris_benefit" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdateHrisBenefitRequest.new(
  hris_benefit: Models::Shared::HrisBenefit.new(
    code: 'FZL1QZ',
    coverage_level: Models::Shared::CoverageLevel::EMPLOYEE_SPOUSE,
    created_at: DateTime.iso8601('2020-06-11T01:24:05.654Z'),
    currency: 'GBP',
    description: 'Cupressus blanditiis supellex adhaero.',
    employer_contribution_amount: 185_006.0,
    employer_contribution_max_amount: 179_093.0,
    employer_contribution_type: Models::Shared::EmployerContributionType::PERCENTAGE,
    frequency: Models::Shared::HrisBenefitFrequency::MONTH,
    id: 'edbb9076-4378-442b-bb3a-d99e5f78e259',
    is_active: false,
    metadata: [],
    name: 'Unbranded Wooden Keyboard',
    tax: Models::Shared::Tax::PRE_TAX,
    type: Models::Shared::HrisBenefitType::EMPLOYER_TAX_CONTRIBUTION,
    updated_at: DateTime.iso8601('2025-08-10T09:47:16.128Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.benefit.update_hris_benefit(request: req)

unless res.hris_benefit.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                           | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `request`                                                                                           | [Models::Operations::UpdateHrisBenefitRequest](../../models/operations/updatehrisbenefitrequest.md) | :heavy_check_mark:                                                                                  | The request object to use for the request.                                                          |

### Response

**[T.nilable(Models::Operations::UpdateHrisBenefitResponse)](../../models/operations/updatehrisbenefitresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |