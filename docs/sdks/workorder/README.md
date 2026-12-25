# Workorder

## Overview

### Available Operations

* [create_property_workorder](#create_property_workorder) - Create a workorder
* [get_property_workorder](#get_property_workorder) - Retrieve a workorder
* [list_property_workorders](#list_property_workorders) - List all workorders
* [patch_property_workorder](#patch_property_workorder) - Update a workorder
* [remove_property_workorder](#remove_property_workorder) - Remove a workorder
* [update_property_workorder](#update_property_workorder) - Update a workorder

## create_property_workorder

Creates a PropertyWorkorder. Provide the unified PropertyWorkorder fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyWorkorder.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createPropertyWorkorder" method="post" path="/property/{connection_id}/workorder" example="property_workorder" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.workorder.create_property_workorder(property_workorder: Models::Shared::PropertyWorkorder.new(
  category: 'General',
  completed_at: DateTime.iso8601('2021-12-16T19:57:39.425Z'),
  cost_amount: 1363.0,
  created_at: DateTime.iso8601('2020-02-29T13:01:14.602Z'),
  currency: 'USD',
  description: 'Substantia confido accommodo verumtamen valetudo numquam.',
  due_at: DateTime.iso8601('2024-01-05T21:50:39.334Z'),
  id: '5b8053ff-1b74-4fcb-ad89-773e03645ca9',
  is_entry_permitted: false,
  metadata: [],
  name: 'Broken dishwasher',
  priority: Models::Shared::Priority::HIGH,
  scheduled_at: DateTime.iso8601('2024-01-02T03:43:37.840Z'),
  status: Models::Shared::PropertyWorkorderStatus::COMPLETED,
  updated_at: DateTime.iso8601('2020-11-29T13:05:08.641Z')
), connection_id: '<id>')

unless res.property_workorder.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `property_workorder`                                                                                                                             | [Models::Shared::PropertyWorkorder](../../models/shared/propertyworkorder.md)                                                                    | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreatePropertyWorkorderQueryParamFields](../../models/operations/createpropertyworkorderqueryparamfields.md)>      | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreatePropertyWorkorderResponse)](../../models/operations/createpropertyworkorderresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_property_workorder

Retrieves a single PropertyWorkorder by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getPropertyWorkorder" method="get" path="/property/{connection_id}/workorder/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.workorder.get_property_workorder(connection_id: '<id>', id: '<id>')

unless res.property_workorder.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Workorder                                                                                                                              |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetPropertyWorkorderQueryParamFields](../../models/operations/getpropertyworkorderqueryparamfields.md)>            | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetPropertyWorkorderResponse)](../../models/operations/getpropertyworkorderresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_property_workorders

Returns a list of PropertyWorkorders. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listPropertyWorkorders" method="get" path="/property/{connection_id}/workorder" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListPropertyWorkordersRequest.new(
  connection_id: '<id>'
)
res = s.workorder.list_property_workorders(request: req)

unless res.property_workorders.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                     | Type                                                                                                          | Required                                                                                                      | Description                                                                                                   |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                     | [Models::Operations::ListPropertyWorkordersRequest](../../models/operations/listpropertyworkordersrequest.md) | :heavy_check_mark:                                                                                            | The request object to use for the request.                                                                    |

### Response

**[T.nilable(Models::Operations::ListPropertyWorkordersResponse)](../../models/operations/listpropertyworkordersresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_property_workorder

Updates the PropertyWorkorder identified by `id`. Provide the unified PropertyWorkorder fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchPropertyWorkorder" method="patch" path="/property/{connection_id}/workorder/{id}" example="property_workorder" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchPropertyWorkorderRequest.new(
  property_workorder: Models::Shared::PropertyWorkorder.new(
    category: 'General',
    completed_at: DateTime.iso8601('2021-12-16T19:57:39.426Z'),
    cost_amount: 1363.0,
    created_at: DateTime.iso8601('2020-02-29T13:01:14.602Z'),
    currency: 'USD',
    description: 'Substantia confido accommodo verumtamen valetudo numquam.',
    due_at: DateTime.iso8601('2024-01-05T21:50:39.334Z'),
    id: '294cef26-6aee-4f8c-8a99-b052039b3a5f',
    is_entry_permitted: false,
    metadata: [],
    name: 'Broken dishwasher',
    priority: Models::Shared::Priority::HIGH,
    scheduled_at: DateTime.iso8601('2024-01-02T03:43:37.840Z'),
    status: Models::Shared::PropertyWorkorderStatus::COMPLETED,
    updated_at: DateTime.iso8601('2020-11-29T13:05:08.641Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.workorder.patch_property_workorder(request: req)

unless res.property_workorder.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                     | Type                                                                                                          | Required                                                                                                      | Description                                                                                                   |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                     | [Models::Operations::PatchPropertyWorkorderRequest](../../models/operations/patchpropertyworkorderrequest.md) | :heavy_check_mark:                                                                                            | The request object to use for the request.                                                                    |

### Response

**[T.nilable(Models::Operations::PatchPropertyWorkorderResponse)](../../models/operations/patchpropertyworkorderresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## remove_property_workorder

Deletes the PropertyWorkorder identified by `id`.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removePropertyWorkorder" method="delete" path="/property/{connection_id}/workorder/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.workorder.remove_property_workorder(connection_id: '<id>', id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                                          | Required                                                                                                                                                                                                                                      | Description                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connection_id`                                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the connection                                                                                                                                                                                                                          |
| `id`                                                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the Workorder                                                                                                                                                                                                                           |
| `notify`                                                                                                                                                                                                                                      | *T.nilable(T::Boolean)*                                                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                            | Whether to notify the people or systems attached to this resource (e.g. a calendar event's attendees) about its deletion. Only applies where the integration supports it; ignored otherwise. When omitted, the integration's default applies. |

### Response

**[T.nilable(Models::Operations::RemovePropertyWorkorderResponse)](../../models/operations/removepropertyworkorderresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_property_workorder

Updates the PropertyWorkorder identified by `id`. Provide the unified PropertyWorkorder fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updatePropertyWorkorder" method="put" path="/property/{connection_id}/workorder/{id}" example="property_workorder" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdatePropertyWorkorderRequest.new(
  property_workorder: Models::Shared::PropertyWorkorder.new(
    category: 'General',
    completed_at: DateTime.iso8601('2021-12-16T19:57:39.426Z'),
    cost_amount: 1363.0,
    created_at: DateTime.iso8601('2020-02-29T13:01:14.602Z'),
    currency: 'USD',
    description: 'Substantia confido accommodo verumtamen valetudo numquam.',
    due_at: DateTime.iso8601('2024-01-05T21:50:39.334Z'),
    id: '294cef26-6aee-4f8c-8a99-b052039b3a5f',
    is_entry_permitted: false,
    metadata: [],
    name: 'Broken dishwasher',
    priority: Models::Shared::Priority::HIGH,
    scheduled_at: DateTime.iso8601('2024-01-02T03:43:37.840Z'),
    status: Models::Shared::PropertyWorkorderStatus::COMPLETED,
    updated_at: DateTime.iso8601('2020-11-29T13:05:08.641Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.workorder.update_property_workorder(request: req)

unless res.property_workorder.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                       | Type                                                                                                            | Required                                                                                                        | Description                                                                                                     |
| --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                       | [Models::Operations::UpdatePropertyWorkorderRequest](../../models/operations/updatepropertyworkorderrequest.md) | :heavy_check_mark:                                                                                              | The request object to use for the request.                                                                      |

### Response

**[T.nilable(Models::Operations::UpdatePropertyWorkorderResponse)](../../models/operations/updatepropertyworkorderresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |