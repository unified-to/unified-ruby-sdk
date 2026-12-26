# Building

## Overview

### Available Operations

* [create_property_building](#create_property_building) - Create a building
* [get_property_building](#get_property_building) - Retrieve a building
* [list_property_buildings](#list_property_buildings) - List all buildings
* [patch_property_building](#patch_property_building) - Update a building
* [remove_property_building](#remove_property_building) - Remove a building
* [update_property_building](#update_property_building) - Update a building

## create_property_building

Creates a PropertyBuilding. Provide the unified PropertyBuilding fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyBuilding.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createPropertyBuilding" method="post" path="/property/{connection_id}/building" example="property_building" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.building.create_property_building(property_building: Models::Shared::PropertyBuilding.new(
  address: Models::Shared::PropertyPropertyBuildingAddress.new(
    address1: '29067 West Street',
    city: 'West Noemy',
    country: 'United States',
    country_code: 'US',
    postal_code: '72912-3359',
    region: 'Arkansas',
    region_code: 'NJ'
  ),
  created_at: DateTime.iso8601('2023-05-07T18:53:59.761Z'),
  description: 'Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident.',
  emails: [
    Models::Shared::PropertyEmail.new(
      email: 'Nathan_Walter@gmail.com',
      type: Models::Shared::PropertyEmailType::WORK
    ),
  ],
  id: '37519976-40f3-47c8-8f5a-3e0475f62f4f',
  image_urls: [
    'https://picsum.photos/seed/iKwTH/3933/54',
  ],
  is_active: false,
  latitude: -57.9167,
  longitude: 167.1389,
  metadata: [],
  name: 'Murphy Ways Lofts',
  telephones: [
    Models::Shared::PropertyTelephone.new(
      telephone: '+19309710348',
      type: Models::Shared::PropertyTelephoneType::WORK
    ),
  ],
  timezone: 'America/Los_Angeles',
  type: Models::Shared::PropertyBuildingType::STUDENT,
  unit_count: 132.0,
  updated_at: DateTime.iso8601('2026-10-10T09:20:13.094Z'),
  year_built: 1963.0
), connection_id: '<id>')

unless res.property_building.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `property_building`                                                                                                                              | [Models::Shared::PropertyBuilding](../../models/shared/propertybuilding.md)                                                                      | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreatePropertyBuildingQueryParamFields](../../models/operations/createpropertybuildingqueryparamfields.md)>        | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreatePropertyBuildingResponse)](../../models/operations/createpropertybuildingresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_property_building

Retrieves a single PropertyBuilding by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getPropertyBuilding" method="get" path="/property/{connection_id}/building/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.building.get_property_building(connection_id: '<id>', id: '<id>')

unless res.property_building.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Building                                                                                                                               |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetPropertyBuildingQueryParamFields](../../models/operations/getpropertybuildingqueryparamfields.md)>              | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetPropertyBuildingResponse)](../../models/operations/getpropertybuildingresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_property_buildings

Returns a list of PropertyBuildings. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listPropertyBuildings" method="get" path="/property/{connection_id}/building" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListPropertyBuildingsRequest.new(
  connection_id: '<id>'
)
res = s.building.list_property_buildings(request: req)

unless res.property_buildings.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                   | [Models::Operations::ListPropertyBuildingsRequest](../../models/operations/listpropertybuildingsrequest.md) | :heavy_check_mark:                                                                                          | The request object to use for the request.                                                                  |

### Response

**[T.nilable(Models::Operations::ListPropertyBuildingsResponse)](../../models/operations/listpropertybuildingsresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_property_building

Updates the PropertyBuilding identified by `id`. Provide the unified PropertyBuilding fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchPropertyBuilding" method="patch" path="/property/{connection_id}/building/{id}" example="property_building" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchPropertyBuildingRequest.new(
  property_building: Models::Shared::PropertyBuilding.new(
    address: Models::Shared::PropertyPropertyBuildingAddress.new(
      address1: '29067 West Street',
      city: 'West Noemy',
      country: 'United States',
      country_code: 'US',
      postal_code: '72912-3359',
      region: 'Arkansas',
      region_code: 'NJ'
    ),
    created_at: DateTime.iso8601('2023-05-07T18:53:59.761Z'),
    description: 'Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident.',
    emails: [
      Models::Shared::PropertyEmail.new(
        email: 'Nathan_Walter@gmail.com',
        type: Models::Shared::PropertyEmailType::WORK
      ),
    ],
    id: '129b7c3d-7bea-4051-bcab-8b4ea77a0548',
    image_urls: [
      'https://picsum.photos/seed/iKwTH/3933/54',
    ],
    is_active: false,
    latitude: -57.9167,
    longitude: 167.1389,
    metadata: [],
    name: 'Murphy Ways Lofts',
    telephones: [
      Models::Shared::PropertyTelephone.new(
        telephone: '+19309710348',
        type: Models::Shared::PropertyTelephoneType::WORK
      ),
    ],
    timezone: 'America/Los_Angeles',
    type: Models::Shared::PropertyBuildingType::STUDENT,
    unit_count: 132.0,
    updated_at: DateTime.iso8601('2026-10-10T09:20:13.103Z'),
    year_built: 1963.0
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.building.patch_property_building(request: req)

unless res.property_building.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                   | [Models::Operations::PatchPropertyBuildingRequest](../../models/operations/patchpropertybuildingrequest.md) | :heavy_check_mark:                                                                                          | The request object to use for the request.                                                                  |

### Response

**[T.nilable(Models::Operations::PatchPropertyBuildingResponse)](../../models/operations/patchpropertybuildingresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## remove_property_building

Deletes the PropertyBuilding identified by `id`.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removePropertyBuilding" method="delete" path="/property/{connection_id}/building/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.building.remove_property_building(connection_id: '<id>', id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                                          | Required                                                                                                                                                                                                                                      | Description                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connection_id`                                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the connection                                                                                                                                                                                                                          |
| `id`                                                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the Building                                                                                                                                                                                                                            |
| `notify`                                                                                                                                                                                                                                      | *T.nilable(T::Boolean)*                                                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                            | Whether to notify the people or systems attached to this resource (e.g. a calendar event's attendees) about its deletion. Only applies where the integration supports it; ignored otherwise. When omitted, the integration's default applies. |

### Response

**[T.nilable(Models::Operations::RemovePropertyBuildingResponse)](../../models/operations/removepropertybuildingresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_property_building

Updates the PropertyBuilding identified by `id`. Provide the unified PropertyBuilding fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updatePropertyBuilding" method="put" path="/property/{connection_id}/building/{id}" example="property_building" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdatePropertyBuildingRequest.new(
  property_building: Models::Shared::PropertyBuilding.new(
    address: Models::Shared::PropertyPropertyBuildingAddress.new(
      address1: '29067 West Street',
      city: 'West Noemy',
      country: 'United States',
      country_code: 'US',
      postal_code: '72912-3359',
      region: 'Arkansas',
      region_code: 'NJ'
    ),
    created_at: DateTime.iso8601('2023-05-07T18:53:59.761Z'),
    description: 'Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident.',
    emails: [
      Models::Shared::PropertyEmail.new(
        email: 'Nathan_Walter@gmail.com',
        type: Models::Shared::PropertyEmailType::WORK
      ),
    ],
    id: '129b7c3d-7bea-4051-bcab-8b4ea77a0548',
    image_urls: [
      'https://picsum.photos/seed/iKwTH/3933/54',
    ],
    is_active: false,
    latitude: -57.9167,
    longitude: 167.1389,
    metadata: [],
    name: 'Murphy Ways Lofts',
    telephones: [
      Models::Shared::PropertyTelephone.new(
        telephone: '+19309710348',
        type: Models::Shared::PropertyTelephoneType::WORK
      ),
    ],
    timezone: 'America/Los_Angeles',
    type: Models::Shared::PropertyBuildingType::STUDENT,
    unit_count: 132.0,
    updated_at: DateTime.iso8601('2026-10-10T09:20:13.103Z'),
    year_built: 1963.0
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.building.update_property_building(request: req)

unless res.property_building.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                     | Type                                                                                                          | Required                                                                                                      | Description                                                                                                   |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                     | [Models::Operations::UpdatePropertyBuildingRequest](../../models/operations/updatepropertybuildingrequest.md) | :heavy_check_mark:                                                                                            | The request object to use for the request.                                                                    |

### Response

**[T.nilable(Models::Operations::UpdatePropertyBuildingResponse)](../../models/operations/updatepropertybuildingresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |