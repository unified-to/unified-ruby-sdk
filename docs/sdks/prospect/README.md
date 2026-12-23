# Prospect

## Overview

### Available Operations

* [create_property_prospect](#create_property_prospect) - Create a prospect
* [get_property_prospect](#get_property_prospect) - Retrieve a prospect
* [list_property_prospects](#list_property_prospects) - List all prospects
* [patch_property_prospect](#patch_property_prospect) - Update a prospect
* [remove_property_prospect](#remove_property_prospect) - Remove a prospect
* [update_property_prospect](#update_property_prospect) - Update a prospect

## create_property_prospect

Creates a PropertyProspect. Provide the unified PropertyProspect fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyProspect.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createPropertyProspect" method="post" path="/property/{connection_id}/prospect" example="property_prospect" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.prospect.create_property_prospect(property_prospect: Models::Shared::PropertyProspect.new(
  created_at: DateTime.iso8601('2020-10-31T22:28:29.008Z'),
  currency: 'USD',
  desired_move_in_at: DateTime.iso8601('2024-01-28T11:44:15.995Z'),
  emails: [
    Models::Shared::PropertyEmail.new(
      email: 'kristian.howe@outlook.com',
      type: Models::Shared::PropertyEmailType::HOME
    ),
  ],
  first_name: 'Kristian',
  id: 'faef2d8a-0d9b-4284-b071-e247157ad69a',
  last_name: 'Howe',
  max_rent_amount: 1113.0,
  metadata: [],
  name: 'Kristian Howe',
  source: 'Walk-in',
  status: Models::Shared::PropertyProspectStatus::LEASED,
  telephones: [
    Models::Shared::PropertyTelephone.new(
      telephone: '+12616412510',
      type: Models::Shared::PropertyTelephoneType::MOBILE
    ),
  ],
  updated_at: DateTime.iso8601('2026-11-17T17:42:15.289Z')
), connection_id: '<id>')

unless res.property_prospect.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `property_prospect`                                                                                                                              | [Models::Shared::PropertyProspect](../../models/shared/propertyprospect.md)                                                                      | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreatePropertyProspectQueryParamFields](../../models/operations/createpropertyprospectqueryparamfields.md)>        | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreatePropertyProspectResponse)](../../models/operations/createpropertyprospectresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_property_prospect

Retrieves a single PropertyProspect by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getPropertyProspect" method="get" path="/property/{connection_id}/prospect/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.prospect.get_property_prospect(connection_id: '<id>', id: '<id>')

unless res.property_prospect.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Prospect                                                                                                                               |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetPropertyProspectQueryParamFields](../../models/operations/getpropertyprospectqueryparamfields.md)>              | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetPropertyProspectResponse)](../../models/operations/getpropertyprospectresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_property_prospects

Returns a list of PropertyProspects. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listPropertyProspects" method="get" path="/property/{connection_id}/prospect" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListPropertyProspectsRequest.new(
  connection_id: '<id>'
)
res = s.prospect.list_property_prospects(request: req)

unless res.property_prospects.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                   | [Models::Operations::ListPropertyProspectsRequest](../../models/operations/listpropertyprospectsrequest.md) | :heavy_check_mark:                                                                                          | The request object to use for the request.                                                                  |

### Response

**[T.nilable(Models::Operations::ListPropertyProspectsResponse)](../../models/operations/listpropertyprospectsresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_property_prospect

Updates the PropertyProspect identified by `id`. Provide the unified PropertyProspect fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchPropertyProspect" method="patch" path="/property/{connection_id}/prospect/{id}" example="property_prospect" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchPropertyProspectRequest.new(
  property_prospect: Models::Shared::PropertyProspect.new(
    created_at: DateTime.iso8601('2020-10-31T22:28:29.008Z'),
    currency: 'USD',
    desired_move_in_at: DateTime.iso8601('2024-01-28T11:44:15.995Z'),
    emails: [
      Models::Shared::PropertyEmail.new(
        email: 'kristian.howe@outlook.com',
        type: Models::Shared::PropertyEmailType::HOME
      ),
    ],
    first_name: 'Kristian',
    id: 'b89eb28f-7a13-4076-862b-b7d27922f04d',
    last_name: 'Howe',
    max_rent_amount: 1113.0,
    metadata: [],
    name: 'Kristian Howe',
    source: 'Walk-in',
    status: Models::Shared::PropertyProspectStatus::LEASED,
    telephones: [
      Models::Shared::PropertyTelephone.new(
        telephone: '+12616412510',
        type: Models::Shared::PropertyTelephoneType::MOBILE
      ),
    ],
    updated_at: DateTime.iso8601('2026-11-17T17:42:15.297Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.prospect.patch_property_prospect(request: req)

unless res.property_prospect.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                   | [Models::Operations::PatchPropertyProspectRequest](../../models/operations/patchpropertyprospectrequest.md) | :heavy_check_mark:                                                                                          | The request object to use for the request.                                                                  |

### Response

**[T.nilable(Models::Operations::PatchPropertyProspectResponse)](../../models/operations/patchpropertyprospectresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## remove_property_prospect

Deletes the PropertyProspect identified by `id`.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removePropertyProspect" method="delete" path="/property/{connection_id}/prospect/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.prospect.remove_property_prospect(connection_id: '<id>', id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                                          | Required                                                                                                                                                                                                                                      | Description                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connection_id`                                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the connection                                                                                                                                                                                                                          |
| `id`                                                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the Prospect                                                                                                                                                                                                                            |
| `notify`                                                                                                                                                                                                                                      | *T.nilable(T::Boolean)*                                                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                            | Whether to notify the people or systems attached to this resource (e.g. a calendar event's attendees) about its deletion. Only applies where the integration supports it; ignored otherwise. When omitted, the integration's default applies. |

### Response

**[T.nilable(Models::Operations::RemovePropertyProspectResponse)](../../models/operations/removepropertyprospectresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_property_prospect

Updates the PropertyProspect identified by `id`. Provide the unified PropertyProspect fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updatePropertyProspect" method="put" path="/property/{connection_id}/prospect/{id}" example="property_prospect" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdatePropertyProspectRequest.new(
  property_prospect: Models::Shared::PropertyProspect.new(
    created_at: DateTime.iso8601('2020-10-31T22:28:29.008Z'),
    currency: 'USD',
    desired_move_in_at: DateTime.iso8601('2024-01-28T11:44:15.995Z'),
    emails: [
      Models::Shared::PropertyEmail.new(
        email: 'kristian.howe@outlook.com',
        type: Models::Shared::PropertyEmailType::HOME
      ),
    ],
    first_name: 'Kristian',
    id: 'b89eb28f-7a13-4076-862b-b7d27922f04d',
    last_name: 'Howe',
    max_rent_amount: 1113.0,
    metadata: [],
    name: 'Kristian Howe',
    source: 'Walk-in',
    status: Models::Shared::PropertyProspectStatus::LEASED,
    telephones: [
      Models::Shared::PropertyTelephone.new(
        telephone: '+12616412510',
        type: Models::Shared::PropertyTelephoneType::MOBILE
      ),
    ],
    updated_at: DateTime.iso8601('2026-11-17T17:42:15.297Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.prospect.update_property_prospect(request: req)

unless res.property_prospect.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                     | Type                                                                                                          | Required                                                                                                      | Description                                                                                                   |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                     | [Models::Operations::UpdatePropertyProspectRequest](../../models/operations/updatepropertyprospectrequest.md) | :heavy_check_mark:                                                                                            | The request object to use for the request.                                                                    |

### Response

**[T.nilable(Models::Operations::UpdatePropertyProspectResponse)](../../models/operations/updatepropertyprospectresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |