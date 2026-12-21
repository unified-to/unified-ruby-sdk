# Listing

## Overview

### Available Operations

* [create_property_listing](#create_property_listing) - Create a listing
* [get_property_listing](#get_property_listing) - Retrieve a listing
* [list_property_listings](#list_property_listings) - List all listings
* [patch_property_listing](#patch_property_listing) - Update a listing
* [remove_property_listing](#remove_property_listing) - Remove a listing
* [update_property_listing](#update_property_listing) - Update a listing

## create_property_listing

Creates a PropertyListing. Provide the unified PropertyListing fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyListing.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createPropertyListing" method="post" path="/property/{connection_id}/listing" example="property_listing" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.listing.create_property_listing(property_listing: Models::Shared::PropertyListing.new(
  address: Models::Shared::PropertyPropertyListingAddress.new(
    address1: '7424 1st Avenue',
    city: 'Porterville',
    country: 'United States',
    country_code: 'US',
    postal_code: '95594-3059',
    region: 'Louisiana',
    region_code: 'ID'
  ),
  amenities: [
    'Wifi',
    'Kitchen',
    'Free parking',
  ],
  bathrooms: 1.0,
  bedrooms: 4.0,
  beds: 8.0,
  channels: [
    Models::Shared::PropertyChannel.new(
      name: 'Booking.com',
      web_url: 'https://gentle-flat.name'
    ),
  ],
  check_in_end_time: '22:00',
  check_in_start_time: '15:00',
  check_out_time: '11:00',
  cleaning_fee_amount: 134.0,
  created_at: DateTime.iso8601('2021-01-08T09:27:35.485Z'),
  currency: 'USD',
  description: 'Cruentus demoror censura caveo sponte statim. Cursim angulus arbitro barba summopere subnecto curto vulticulus comparo surgo. Carmen deputo defluo abscido conatus arbustum sequi abbas complectus demum.',
  house_rules: 'No smoking. No parties or events.',
  id: 'e8dafba6-a4ec-4cfd-bbf5-77b5f1c2183d',
  image_urls: [
    'https://picsum.photos/seed/cCdY57x3Vw/2822/2061',
    'https://picsum.photos/seed/nH6zsBCr/1004/2259',
  ],
  latitude: -73.4369,
  longitude: 97.314,
  max_nights: 15.0,
  max_occupancy: 5.0,
  metadata: [],
  min_nights: 1.0,
  name: 'ironclad Loft',
  rating: 4.9,
  review_count: 343.0,
  start_price_amount: 470.0,
  timezone: 'America/Los_Angeles',
  type: Models::Shared::PropertyListingType::ROOM,
  updated_at: DateTime.iso8601('2026-10-26T15:18:46.387Z'),
  web_url: 'https://oval-junior.info'
), connection_id: '<id>')

unless res.property_listing.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `property_listing`                                                                                                                               | [Models::Shared::PropertyListing](../../models/shared/propertylisting.md)                                                                        | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreatePropertyListingQueryParamFields](../../models/operations/createpropertylistingqueryparamfields.md)>          | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreatePropertyListingResponse)](../../models/operations/createpropertylistingresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_property_listing

Retrieves a single PropertyListing by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getPropertyListing" method="get" path="/property/{connection_id}/listing/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.listing.get_property_listing(connection_id: '<id>', id: '<id>')

unless res.property_listing.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Listing                                                                                                                                |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetPropertyListingQueryParamFields](../../models/operations/getpropertylistingqueryparamfields.md)>                | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetPropertyListingResponse)](../../models/operations/getpropertylistingresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_property_listings

Returns a list of PropertyListings. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listPropertyListings" method="get" path="/property/{connection_id}/listing" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListPropertyListingsRequest.new(
  connection_id: '<id>'
)
res = s.listing.list_property_listings(request: req)

unless res.property_listings.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                 | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                 | [Models::Operations::ListPropertyListingsRequest](../../models/operations/listpropertylistingsrequest.md) | :heavy_check_mark:                                                                                        | The request object to use for the request.                                                                |

### Response

**[T.nilable(Models::Operations::ListPropertyListingsResponse)](../../models/operations/listpropertylistingsresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_property_listing

Updates the PropertyListing identified by `id`. Provide the unified PropertyListing fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchPropertyListing" method="patch" path="/property/{connection_id}/listing/{id}" example="property_listing" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchPropertyListingRequest.new(
  property_listing: Models::Shared::PropertyListing.new(
    address: Models::Shared::PropertyPropertyListingAddress.new(
      address1: '7424 1st Avenue',
      city: 'Porterville',
      country: 'United States',
      country_code: 'US',
      postal_code: '95594-3059',
      region: 'Louisiana',
      region_code: 'ID'
    ),
    amenities: [
      'Wifi',
      'Kitchen',
      'Free parking',
    ],
    bathrooms: 1.0,
    bedrooms: 4.0,
    beds: 8.0,
    channels: [
      Models::Shared::PropertyChannel.new(
        name: 'Booking.com',
        web_url: 'https://gentle-flat.name'
      ),
    ],
    check_in_end_time: '22:00',
    check_in_start_time: '15:00',
    check_out_time: '11:00',
    cleaning_fee_amount: 134.0,
    created_at: DateTime.iso8601('2021-01-08T09:27:35.485Z'),
    currency: 'USD',
    description: 'Cruentus demoror censura caveo sponte statim. Cursim angulus arbitro barba summopere subnecto curto vulticulus comparo surgo. Carmen deputo defluo abscido conatus arbustum sequi abbas complectus demum.',
    house_rules: 'No smoking. No parties or events.',
    id: '0dfec3d6-100e-4c5a-a21c-56399f1e1383',
    image_urls: [
      'https://picsum.photos/seed/cCdY57x3Vw/2822/2061',
      'https://picsum.photos/seed/nH6zsBCr/1004/2259',
    ],
    latitude: -73.4369,
    longitude: 97.314,
    max_nights: 15.0,
    max_occupancy: 5.0,
    metadata: [],
    min_nights: 1.0,
    name: 'ironclad Loft',
    rating: 4.9,
    review_count: 343.0,
    start_price_amount: 470.0,
    timezone: 'America/Los_Angeles',
    type: Models::Shared::PropertyListingType::ROOM,
    updated_at: DateTime.iso8601('2026-10-26T15:18:46.398Z'),
    web_url: 'https://oval-junior.info'
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.listing.patch_property_listing(request: req)

unless res.property_listing.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                 | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                 | [Models::Operations::PatchPropertyListingRequest](../../models/operations/patchpropertylistingrequest.md) | :heavy_check_mark:                                                                                        | The request object to use for the request.                                                                |

### Response

**[T.nilable(Models::Operations::PatchPropertyListingResponse)](../../models/operations/patchpropertylistingresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## remove_property_listing

Deletes the PropertyListing identified by `id`.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removePropertyListing" method="delete" path="/property/{connection_id}/listing/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.listing.remove_property_listing(connection_id: '<id>', id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                                          | Required                                                                                                                                                                                                                                      | Description                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connection_id`                                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the connection                                                                                                                                                                                                                          |
| `id`                                                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the Listing                                                                                                                                                                                                                             |
| `notify`                                                                                                                                                                                                                                      | *T.nilable(T::Boolean)*                                                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                            | Whether to notify the people or systems attached to this resource (e.g. a calendar event's attendees) about its deletion. Only applies where the integration supports it; ignored otherwise. When omitted, the integration's default applies. |

### Response

**[T.nilable(Models::Operations::RemovePropertyListingResponse)](../../models/operations/removepropertylistingresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_property_listing

Updates the PropertyListing identified by `id`. Provide the unified PropertyListing fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updatePropertyListing" method="put" path="/property/{connection_id}/listing/{id}" example="property_listing" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdatePropertyListingRequest.new(
  property_listing: Models::Shared::PropertyListing.new(
    address: Models::Shared::PropertyPropertyListingAddress.new(
      address1: '7424 1st Avenue',
      city: 'Porterville',
      country: 'United States',
      country_code: 'US',
      postal_code: '95594-3059',
      region: 'Louisiana',
      region_code: 'ID'
    ),
    amenities: [
      'Wifi',
      'Kitchen',
      'Free parking',
    ],
    bathrooms: 1.0,
    bedrooms: 4.0,
    beds: 8.0,
    channels: [
      Models::Shared::PropertyChannel.new(
        name: 'Booking.com',
        web_url: 'https://gentle-flat.name'
      ),
    ],
    check_in_end_time: '22:00',
    check_in_start_time: '15:00',
    check_out_time: '11:00',
    cleaning_fee_amount: 134.0,
    created_at: DateTime.iso8601('2021-01-08T09:27:35.485Z'),
    currency: 'USD',
    description: 'Cruentus demoror censura caveo sponte statim. Cursim angulus arbitro barba summopere subnecto curto vulticulus comparo surgo. Carmen deputo defluo abscido conatus arbustum sequi abbas complectus demum.',
    house_rules: 'No smoking. No parties or events.',
    id: '0dfec3d6-100e-4c5a-a21c-56399f1e1383',
    image_urls: [
      'https://picsum.photos/seed/cCdY57x3Vw/2822/2061',
      'https://picsum.photos/seed/nH6zsBCr/1004/2259',
    ],
    latitude: -73.4369,
    longitude: 97.314,
    max_nights: 15.0,
    max_occupancy: 5.0,
    metadata: [],
    min_nights: 1.0,
    name: 'ironclad Loft',
    rating: 4.9,
    review_count: 343.0,
    start_price_amount: 470.0,
    timezone: 'America/Los_Angeles',
    type: Models::Shared::PropertyListingType::ROOM,
    updated_at: DateTime.iso8601('2026-10-26T15:18:46.398Z'),
    web_url: 'https://oval-junior.info'
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.listing.update_property_listing(request: req)

unless res.property_listing.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                   | [Models::Operations::UpdatePropertyListingRequest](../../models/operations/updatepropertylistingrequest.md) | :heavy_check_mark:                                                                                          | The request object to use for the request.                                                                  |

### Response

**[T.nilable(Models::Operations::UpdatePropertyListingResponse)](../../models/operations/updatepropertylistingresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |