# Unit

## Overview

### Available Operations

* [create_property_unit](#create_property_unit) - Create an unit
* [get_property_unit](#get_property_unit) - Retrieve an unit
* [list_property_units](#list_property_units) - List all units
* [patch_property_unit](#patch_property_unit) - Update an unit
* [remove_property_unit](#remove_property_unit) - Remove an unit
* [update_property_unit](#update_property_unit) - Update an unit

## create_property_unit

Creates a PropertyUnit. Provide the unified PropertyUnit fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyUnit.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createPropertyUnit" method="post" path="/property/{connection_id}/unit" example="property_unit" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.unit.create_property_unit(property_unit: Models::Shared::PropertyUnit.new(
  amenities: [
    'Dishwasher',
    'In-unit laundry',
    'Balcony',
  ],
  bathrooms: 3.0,
  bedrooms: 2.0,
  created_at: DateTime.iso8601('2022-05-30T23:01:41.452Z'),
  currency: 'USD',
  description: 'Conqueror optio vix fuga voveo.',
  floor: '2',
  id: 'aae4c4e3-7e5b-4cec-95b8-9954c22a938c',
  image_urls: [],
  is_available: false,
  market_rent_amount: 3829.0,
  metadata: [],
  name: '1946',
  square_feet: 598.0,
  status: Models::Shared::PropertyUnitStatus::UNAVAILABLE,
  updated_at: DateTime.iso8601('2026-04-27T00:11:17.711Z')
), connection_id: '<id>')

unless res.property_unit.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `property_unit`                                                                                                                                  | [Models::Shared::PropertyUnit](../../models/shared/propertyunit.md)                                                                              | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreatePropertyUnitQueryParamFields](../../models/operations/createpropertyunitqueryparamfields.md)>                | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreatePropertyUnitResponse)](../../models/operations/createpropertyunitresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_property_unit

Retrieves a single PropertyUnit by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getPropertyUnit" method="get" path="/property/{connection_id}/unit/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.unit.get_property_unit(connection_id: '<id>', id: '<id>')

unless res.property_unit.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Unit                                                                                                                                   |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetPropertyUnitQueryParamFields](../../models/operations/getpropertyunitqueryparamfields.md)>                      | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetPropertyUnitResponse)](../../models/operations/getpropertyunitresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_property_units

Returns a list of PropertyUnits. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listPropertyUnits" method="get" path="/property/{connection_id}/unit" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListPropertyUnitsRequest.new(
  connection_id: '<id>'
)
res = s.unit.list_property_units(request: req)

unless res.property_units.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                           | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `request`                                                                                           | [Models::Operations::ListPropertyUnitsRequest](../../models/operations/listpropertyunitsrequest.md) | :heavy_check_mark:                                                                                  | The request object to use for the request.                                                          |

### Response

**[T.nilable(Models::Operations::ListPropertyUnitsResponse)](../../models/operations/listpropertyunitsresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_property_unit

Updates the PropertyUnit identified by `id`. Provide the unified PropertyUnit fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchPropertyUnit" method="patch" path="/property/{connection_id}/unit/{id}" example="property_unit" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchPropertyUnitRequest.new(
  property_unit: Models::Shared::PropertyUnit.new(
    amenities: [
      'Dishwasher',
      'In-unit laundry',
      'Balcony',
    ],
    bathrooms: 3.0,
    bedrooms: 2.0,
    created_at: DateTime.iso8601('2022-05-30T23:01:41.452Z'),
    currency: 'USD',
    description: 'Conqueror optio vix fuga voveo.',
    floor: '2',
    id: '47e7e48f-b8a6-41a5-b631-5220caae5241',
    image_urls: [],
    is_available: false,
    market_rent_amount: 3829.0,
    metadata: [],
    name: '1946',
    square_feet: 598.0,
    status: Models::Shared::PropertyUnitStatus::UNAVAILABLE,
    updated_at: DateTime.iso8601('2026-04-27T00:11:17.720Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.unit.patch_property_unit(request: req)

unless res.property_unit.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                           | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `request`                                                                                           | [Models::Operations::PatchPropertyUnitRequest](../../models/operations/patchpropertyunitrequest.md) | :heavy_check_mark:                                                                                  | The request object to use for the request.                                                          |

### Response

**[T.nilable(Models::Operations::PatchPropertyUnitResponse)](../../models/operations/patchpropertyunitresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## remove_property_unit

Deletes the PropertyUnit identified by `id`.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removePropertyUnit" method="delete" path="/property/{connection_id}/unit/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.unit.remove_property_unit(connection_id: '<id>', id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                                          | Required                                                                                                                                                                                                                                      | Description                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connection_id`                                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the connection                                                                                                                                                                                                                          |
| `id`                                                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the Unit                                                                                                                                                                                                                                |
| `notify`                                                                                                                                                                                                                                      | *T.nilable(T::Boolean)*                                                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                            | Whether to notify the people or systems attached to this resource (e.g. a calendar event's attendees) about its deletion. Only applies where the integration supports it; ignored otherwise. When omitted, the integration's default applies. |

### Response

**[T.nilable(Models::Operations::RemovePropertyUnitResponse)](../../models/operations/removepropertyunitresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_property_unit

Updates the PropertyUnit identified by `id`. Provide the unified PropertyUnit fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updatePropertyUnit" method="put" path="/property/{connection_id}/unit/{id}" example="property_unit" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdatePropertyUnitRequest.new(
  property_unit: Models::Shared::PropertyUnit.new(
    amenities: [
      'Dishwasher',
      'In-unit laundry',
      'Balcony',
    ],
    bathrooms: 3.0,
    bedrooms: 2.0,
    created_at: DateTime.iso8601('2022-05-30T23:01:41.452Z'),
    currency: 'USD',
    description: 'Conqueror optio vix fuga voveo.',
    floor: '2',
    id: '47e7e48f-b8a6-41a5-b631-5220caae5241',
    image_urls: [],
    is_available: false,
    market_rent_amount: 3829.0,
    metadata: [],
    name: '1946',
    square_feet: 598.0,
    status: Models::Shared::PropertyUnitStatus::UNAVAILABLE,
    updated_at: DateTime.iso8601('2026-04-27T00:11:17.720Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.unit.update_property_unit(request: req)

unless res.property_unit.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                             | Type                                                                                                  | Required                                                                                              | Description                                                                                           |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `request`                                                                                             | [Models::Operations::UpdatePropertyUnitRequest](../../models/operations/updatepropertyunitrequest.md) | :heavy_check_mark:                                                                                    | The request object to use for the request.                                                            |

### Response

**[T.nilable(Models::Operations::UpdatePropertyUnitResponse)](../../models/operations/updatepropertyunitresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |