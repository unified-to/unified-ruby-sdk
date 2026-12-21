# Lease

## Overview

### Available Operations

* [create_property_lease](#create_property_lease) - Create a lease
* [get_property_lease](#get_property_lease) - Retrieve a lease
* [list_property_leases](#list_property_leases) - List all leases
* [patch_property_lease](#patch_property_lease) - Update a lease
* [remove_property_lease](#remove_property_lease) - Remove a lease
* [update_property_lease](#update_property_lease) - Update a lease

## create_property_lease

Creates a PropertyLease. Provide the unified PropertyLease fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyLease.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createPropertyLease" method="post" path="/property/{connection_id}/lease" example="property_lease" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.lease.create_property_lease(property_lease: Models::Shared::PropertyLease.new(
  balance_amount: 0.0,
  created_at: DateTime.iso8601('2023-06-18T17:26:45.443Z'),
  currency: 'USD',
  end_at: DateTime.iso8601('2023-10-11T17:49:50.467Z'),
  id: 'f0f95c62-92ee-4a2d-b3f9-4e01b0bd8d06',
  is_month_to_month: true,
  metadata: [],
  move_in_at: DateTime.iso8601('2022-10-11T17:49:50.467Z'),
  notes: 'Ascisco aliquam vulariter brevis amissio.',
  rent_amount: 974.0,
  start_at: DateTime.iso8601('2022-10-11T17:49:50.467Z'),
  status: Models::Shared::PropertyLeaseStatus::ACTIVE,
  updated_at: DateTime.iso8601('2024-01-26T20:04:56.611Z')
), connection_id: '<id>')

unless res.property_lease.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `property_lease`                                                                                                                                 | [Models::Shared::PropertyLease](../../models/shared/propertylease.md)                                                                            | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreatePropertyLeaseQueryParamFields](../../models/operations/createpropertyleasequeryparamfields.md)>              | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreatePropertyLeaseResponse)](../../models/operations/createpropertyleaseresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_property_lease

Retrieves a single PropertyLease by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getPropertyLease" method="get" path="/property/{connection_id}/lease/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.lease.get_property_lease(connection_id: '<id>', id: '<id>')

unless res.property_lease.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Lease                                                                                                                                  |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetPropertyLeaseQueryParamFields](../../models/operations/getpropertyleasequeryparamfields.md)>                    | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetPropertyLeaseResponse)](../../models/operations/getpropertyleaseresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_property_leases

Returns a list of PropertyLeases. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listPropertyLeases" method="get" path="/property/{connection_id}/lease" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListPropertyLeasesRequest.new(
  connection_id: '<id>'
)
res = s.lease.list_property_leases(request: req)

unless res.property_leases.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                             | Type                                                                                                  | Required                                                                                              | Description                                                                                           |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `request`                                                                                             | [Models::Operations::ListPropertyLeasesRequest](../../models/operations/listpropertyleasesrequest.md) | :heavy_check_mark:                                                                                    | The request object to use for the request.                                                            |

### Response

**[T.nilable(Models::Operations::ListPropertyLeasesResponse)](../../models/operations/listpropertyleasesresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_property_lease

Updates the PropertyLease identified by `id`. Provide the unified PropertyLease fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchPropertyLease" method="patch" path="/property/{connection_id}/lease/{id}" example="property_lease" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchPropertyLeaseRequest.new(
  property_lease: Models::Shared::PropertyLease.new(
    balance_amount: 0.0,
    created_at: DateTime.iso8601('2023-06-18T17:26:45.443Z'),
    currency: 'USD',
    end_at: DateTime.iso8601('2023-10-11T17:49:50.467Z'),
    id: '1908cf4b-1e80-475c-a060-dbe43d7d9860',
    is_month_to_month: true,
    metadata: [],
    move_in_at: DateTime.iso8601('2022-10-11T17:49:50.467Z'),
    notes: 'Ascisco aliquam vulariter brevis amissio.',
    rent_amount: 974.0,
    start_at: DateTime.iso8601('2022-10-11T17:49:50.467Z'),
    status: Models::Shared::PropertyLeaseStatus::ACTIVE,
    updated_at: DateTime.iso8601('2024-01-26T20:04:56.612Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.lease.patch_property_lease(request: req)

unless res.property_lease.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                             | Type                                                                                                  | Required                                                                                              | Description                                                                                           |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `request`                                                                                             | [Models::Operations::PatchPropertyLeaseRequest](../../models/operations/patchpropertyleaserequest.md) | :heavy_check_mark:                                                                                    | The request object to use for the request.                                                            |

### Response

**[T.nilable(Models::Operations::PatchPropertyLeaseResponse)](../../models/operations/patchpropertyleaseresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## remove_property_lease

Deletes the PropertyLease identified by `id`.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removePropertyLease" method="delete" path="/property/{connection_id}/lease/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.lease.remove_property_lease(connection_id: '<id>', id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                                          | Required                                                                                                                                                                                                                                      | Description                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connection_id`                                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the connection                                                                                                                                                                                                                          |
| `id`                                                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the Lease                                                                                                                                                                                                                               |
| `notify`                                                                                                                                                                                                                                      | *T.nilable(T::Boolean)*                                                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                            | Whether to notify the people or systems attached to this resource (e.g. a calendar event's attendees) about its deletion. Only applies where the integration supports it; ignored otherwise. When omitted, the integration's default applies. |

### Response

**[T.nilable(Models::Operations::RemovePropertyLeaseResponse)](../../models/operations/removepropertyleaseresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_property_lease

Updates the PropertyLease identified by `id`. Provide the unified PropertyLease fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updatePropertyLease" method="put" path="/property/{connection_id}/lease/{id}" example="property_lease" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdatePropertyLeaseRequest.new(
  property_lease: Models::Shared::PropertyLease.new(
    balance_amount: 0.0,
    created_at: DateTime.iso8601('2023-06-18T17:26:45.443Z'),
    currency: 'USD',
    end_at: DateTime.iso8601('2023-10-11T17:49:50.467Z'),
    id: '1908cf4b-1e80-475c-a060-dbe43d7d9860',
    is_month_to_month: true,
    metadata: [],
    move_in_at: DateTime.iso8601('2022-10-11T17:49:50.467Z'),
    notes: 'Ascisco aliquam vulariter brevis amissio.',
    rent_amount: 974.0,
    start_at: DateTime.iso8601('2022-10-11T17:49:50.467Z'),
    status: Models::Shared::PropertyLeaseStatus::ACTIVE,
    updated_at: DateTime.iso8601('2024-01-26T20:04:56.612Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.lease.update_property_lease(request: req)

unless res.property_lease.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                               | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `request`                                                                                               | [Models::Operations::UpdatePropertyLeaseRequest](../../models/operations/updatepropertyleaserequest.md) | :heavy_check_mark:                                                                                      | The request object to use for the request.                                                              |

### Response

**[T.nilable(Models::Operations::UpdatePropertyLeaseResponse)](../../models/operations/updatepropertyleaseresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |