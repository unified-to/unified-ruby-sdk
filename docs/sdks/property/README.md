# Property

## Overview

### Available Operations

* [create_analytics_property](#create_analytics_property) - Create a property
* [create_property_building](#create_property_building) - Create a building
* [create_property_charge](#create_property_charge) - Create a charge
* [create_property_conversation](#create_property_conversation) - Create a conversation
* [create_property_guest](#create_property_guest) - Create a guest
* [create_property_lease](#create_property_lease) - Create a lease
* [create_property_listing](#create_property_listing) - Create a listing
* [create_property_payment](#create_property_payment) - Create a payment
* [create_property_prospect](#create_property_prospect) - Create a prospect
* [create_property_quote](#create_property_quote) - Create a quote
* [create_property_reservation](#create_property_reservation) - Create a reservation
* [create_property_resident](#create_property_resident) - Create a resident
* [create_property_unit](#create_property_unit) - Create an unit
* [create_property_workorder](#create_property_workorder) - Create a workorder
* [get_analytics_property](#get_analytics_property) - Retrieve a property
* [get_property_building](#get_property_building) - Retrieve a building
* [get_property_charge](#get_property_charge) - Retrieve a charge
* [get_property_conversation](#get_property_conversation) - Retrieve a conversation
* [get_property_guest](#get_property_guest) - Retrieve a guest
* [get_property_lease](#get_property_lease) - Retrieve a lease
* [get_property_listing](#get_property_listing) - Retrieve a listing
* [get_property_payment](#get_property_payment) - Retrieve a payment
* [get_property_prospect](#get_property_prospect) - Retrieve a prospect
* [get_property_rateplan](#get_property_rateplan) - Retrieve a rateplan
* [get_property_reservation](#get_property_reservation) - Retrieve a reservation
* [get_property_resident](#get_property_resident) - Retrieve a resident
* [get_property_review](#get_property_review) - Retrieve a review
* [get_property_unit](#get_property_unit) - Retrieve an unit
* [get_property_unittype](#get_property_unittype) - Retrieve an unittype
* [get_property_workorder](#get_property_workorder) - Retrieve a workorder
* [list_analytics_properties](#list_analytics_properties) - List all properties
* [list_property_availabilities](#list_property_availabilities) - List all availabilities
* [list_property_buildings](#list_property_buildings) - List all buildings
* [list_property_charges](#list_property_charges) - List all charges
* [list_property_conversations](#list_property_conversations) - List all conversations
* [list_property_guests](#list_property_guests) - List all guests
* [list_property_leases](#list_property_leases) - List all leases
* [list_property_listings](#list_property_listings) - List all listings
* [list_property_payments](#list_property_payments) - List all payments
* [list_property_prospects](#list_property_prospects) - List all prospects
* [list_property_rateplans](#list_property_rateplans) - List all rateplans
* [list_property_reservations](#list_property_reservations) - List all reservations
* [list_property_residents](#list_property_residents) - List all residents
* [list_property_reviews](#list_property_reviews) - List all reviews
* [list_property_units](#list_property_units) - List all units
* [list_property_unittypes](#list_property_unittypes) - List all unittypes
* [list_property_workorders](#list_property_workorders) - List all workorders
* [patch_analytics_property](#patch_analytics_property) - Update a property
* [patch_property_building](#patch_property_building) - Update a building
* [patch_property_charge](#patch_property_charge) - Update a charge
* [patch_property_guest](#patch_property_guest) - Update a guest
* [patch_property_lease](#patch_property_lease) - Update a lease
* [patch_property_listing](#patch_property_listing) - Update a listing
* [patch_property_payment](#patch_property_payment) - Update a payment
* [patch_property_prospect](#patch_property_prospect) - Update a prospect
* [patch_property_reservation](#patch_property_reservation) - Update a reservation
* [patch_property_resident](#patch_property_resident) - Update a resident
* [patch_property_review](#patch_property_review) - Update a review
* [patch_property_unit](#patch_property_unit) - Update an unit
* [patch_property_workorder](#patch_property_workorder) - Update a workorder
* [remove_analytics_property](#remove_analytics_property) - Remove a property
* [remove_property_building](#remove_property_building) - Remove a building
* [remove_property_charge](#remove_property_charge) - Remove a charge
* [remove_property_guest](#remove_property_guest) - Remove a guest
* [remove_property_lease](#remove_property_lease) - Remove a lease
* [remove_property_listing](#remove_property_listing) - Remove a listing
* [remove_property_payment](#remove_property_payment) - Remove a payment
* [remove_property_prospect](#remove_property_prospect) - Remove a prospect
* [remove_property_reservation](#remove_property_reservation) - Remove a reservation
* [remove_property_resident](#remove_property_resident) - Remove a resident
* [remove_property_unit](#remove_property_unit) - Remove an unit
* [remove_property_workorder](#remove_property_workorder) - Remove a workorder
* [update_analytics_property](#update_analytics_property) - Update a property
* [update_property_building](#update_property_building) - Update a building
* [update_property_charge](#update_property_charge) - Update a charge
* [update_property_guest](#update_property_guest) - Update a guest
* [update_property_lease](#update_property_lease) - Update a lease
* [update_property_listing](#update_property_listing) - Update a listing
* [update_property_payment](#update_property_payment) - Update a payment
* [update_property_prospect](#update_property_prospect) - Update a prospect
* [update_property_reservation](#update_property_reservation) - Update a reservation
* [update_property_resident](#update_property_resident) - Update a resident
* [update_property_review](#update_property_review) - Update a review
* [update_property_unit](#update_property_unit) - Update an unit
* [update_property_workorder](#update_property_workorder) - Update a workorder

## create_analytics_property

Creates a AnalyticsProperty. Provide the unified AnalyticsProperty fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AnalyticsProperty.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createAnalyticsProperty" method="post" path="/analytics/{connection_id}/property" example="analytics_property" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.property.create_analytics_property(analytics_property: Models::Shared::AnalyticsProperty.new(
  created_at: DateTime.iso8601('2021-09-05T19:04:58.430Z'),
  currency: 'USD',
  id: '02ed1102-740e-4337-aae4-12a15c128626',
  name: 'Graham - Glover',
  timezone: 'UTC',
  updated_at: DateTime.iso8601('2021-09-15T04:05:27.512Z')
), connection_id: '<id>')

unless res.analytics_property.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `analytics_property`                                                                                                                             | [Models::Shared::AnalyticsProperty](../../models/shared/analyticsproperty.md)                                                                    | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreateAnalyticsPropertyQueryParamFields](../../models/operations/createanalyticspropertyqueryparamfields.md)>      | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreateAnalyticsPropertyResponse)](../../models/operations/createanalyticspropertyresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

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
res = s.property.create_property_building(property_building: Models::Shared::PropertyBuilding.new(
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

## create_property_charge

Creates a PropertyCharge. Provide the unified PropertyCharge fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyCharge.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createPropertyCharge" method="post" path="/property/{connection_id}/charge" example="property_charge" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.property.create_property_charge(property_charge: Models::Shared::PropertyCharge.new(
  balance_amount: 2174.0,
  created_at: DateTime.iso8601('2020-02-13T15:06:35.052Z'),
  currency: 'USD',
  due_at: DateTime.iso8601('2023-06-13T08:54:02.758Z'),
  id: 'f1daff3f-e973-4d93-a09d-d77150f27482',
  is_recurring: true,
  metadata: [],
  name: 'Rent',
  posted_at: DateTime.iso8601('2023-06-13T08:54:02.758Z'),
  total_amount: 2174.0,
  type: Models::Shared::PropertyChargeType::RENT,
  updated_at: DateTime.iso8601('2021-08-09T13:34:54.584Z')
), connection_id: '<id>')

unless res.property_charge.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `property_charge`                                                                                                                                | [Models::Shared::PropertyCharge](../../models/shared/propertycharge.md)                                                                          | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreatePropertyChargeQueryParamFields](../../models/operations/createpropertychargequeryparamfields.md)>            | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreatePropertyChargeResponse)](../../models/operations/createpropertychargeresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## create_property_conversation

Creates a PropertyConversation. Provide the unified PropertyConversation fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyConversation.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createPropertyConversation" method="post" path="/property/{connection_id}/conversation" example="property_conversation" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.property.create_property_conversation(property_conversation: Models::Shared::PropertyConversation.new(
  created_at: DateTime.iso8601('2022-06-20T00:02:46.530Z'),
  guest_name: 'Maida Funk',
  id: 'c9ef9841-bb73-4855-897c-6c3bac8d6434',
  is_unread: false,
  messages: [
    Models::Shared::PropertyMessage.new(
      attachments: [],
      created_at: DateTime.iso8601('2025-05-29T10:28:26.089Z'),
      id: '57958135-4d17-4edd-aa00-62d2cc6e4ca4',
      is_automatic: false,
      message: 'Sophismata admitto colo.',
      sender_name: 'Maida Funk',
      sender_type: Models::Shared::SenderType::GUEST
    ),
    Models::Shared::PropertyMessage.new(
      attachments: [],
      created_at: DateTime.iso8601('2026-06-25T04:57:40.729Z'),
      id: '04e92bd0-b947-4349-a9dd-cc06f160f005',
      message: 'Aufero torrens tonsor aequitas torqueo curiositas cimentarius repellendus auditor.',
      sender_name: 'Alysson Sanford',
      sender_type: Models::Shared::SenderType::HOST
    ),
  ],
  metadata: [],
  source: 'Airbnb',
  updated_at: DateTime.iso8601('2026-06-25T04:57:40.729Z')
), connection_id: '<id>')

unless res.property_conversation.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                         | Type                                                                                                                                              | Required                                                                                                                                          | Description                                                                                                                                       |
| ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `property_conversation`                                                                                                                           | [Models::Shared::PropertyConversation](../../models/shared/propertyconversation.md)                                                               | :heavy_check_mark:                                                                                                                                | N/A                                                                                                                                               |
| `connection_id`                                                                                                                                   | *::String*                                                                                                                                        | :heavy_check_mark:                                                                                                                                | ID of the connection                                                                                                                              |
| `fields_`                                                                                                                                         | T::Array<[Models::Operations::CreatePropertyConversationQueryParamFields](../../models/operations/createpropertyconversationqueryparamfields.md)> | :heavy_minus_sign:                                                                                                                                | Fields to return                                                                                                                                  |
| `raw`                                                                                                                                             | *T.nilable(::String)*                                                                                                                             | :heavy_minus_sign:                                                                                                                                | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar  |

### Response

**[T.nilable(Models::Operations::CreatePropertyConversationResponse)](../../models/operations/createpropertyconversationresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## create_property_guest

Creates a PropertyGuest. Provide the unified PropertyGuest fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyGuest.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createPropertyGuest" method="post" path="/property/{connection_id}/guest" example="property_guest" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.property.create_property_guest(property_guest: Models::Shared::PropertyGuest.new(
  address: Models::Shared::PropertyPropertyGuestAddress.new(
    address1: '5781 Jules Rest',
    city: 'Brandiborough',
    country: 'Uruguay',
    country_code: 'IS',
    postal_code: '29167',
    region: 'Mississippi'
  ),
  company_name: 'Hettinger - Lockman',
  created_at: DateTime.iso8601('2021-10-17T05:59:05.070Z'),
  emails: [
    Models::Shared::PropertyEmail.new(
      email: 'ed.pacocha@icloud.com',
      type: Models::Shared::PropertyEmailType::HOME
    ),
  ],
  first_name: 'Ed',
  id: '4b05ee7d-cd14-4aff-8e21-b0747be55d67',
  image_url: 'https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/48.jpg',
  language: 'es',
  last_name: 'Pacocha',
  metadata: [],
  name: 'Ed Pacocha',
  nationality: 'AW',
  notes: 'Officia cinis corrumpo conspergo delibero contra bos repellat.',
  telephones: [
    Models::Shared::PropertyTelephone.new(
      telephone: '+14843285877',
      type: Models::Shared::PropertyTelephoneType::MOBILE
    ),
  ],
  updated_at: DateTime.iso8601('2025-08-14T11:19:48.800Z')
), connection_id: '<id>')

unless res.property_guest.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `property_guest`                                                                                                                                 | [Models::Shared::PropertyGuest](../../models/shared/propertyguest.md)                                                                            | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreatePropertyGuestQueryParamFields](../../models/operations/createpropertyguestqueryparamfields.md)>              | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreatePropertyGuestResponse)](../../models/operations/createpropertyguestresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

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
res = s.property.create_property_lease(property_lease: Models::Shared::PropertyLease.new(
  balance_amount: 0.0,
  created_at: DateTime.iso8601('2023-06-18T17:26:45.443Z'),
  currency: 'USD',
  end_at: DateTime.iso8601('2023-10-11T17:49:50.467Z'),
  id: 'd52a6b08-9db8-450f-8c14-6134a8803bff',
  is_month_to_month: true,
  metadata: [],
  move_in_at: DateTime.iso8601('2022-10-11T17:49:50.467Z'),
  notes: 'Ascisco aliquam vulariter brevis amissio.',
  rent_amount: 974.0,
  start_at: DateTime.iso8601('2022-10-11T17:49:50.467Z'),
  status: Models::Shared::PropertyLeaseStatus::ACTIVE,
  updated_at: DateTime.iso8601('2024-01-27T20:20:49.909Z')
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
res = s.property.create_property_listing(property_listing: Models::Shared::PropertyListing.new(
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
  id: 'bf06a4bd-8eab-4b83-9589-b78af6c6f4c0',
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
  updated_at: DateTime.iso8601('2026-11-01T07:40:44.802Z'),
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

## create_property_payment

Creates a PropertyPayment. Provide the unified PropertyPayment fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyPayment.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createPropertyPayment" method="post" path="/property/{connection_id}/payment" example="property_payment" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.property.create_property_payment(property_payment: Models::Shared::PropertyPayment.new(
  created_at: DateTime.iso8601('2021-04-12T17:20:54.352Z'),
  currency: 'USD',
  id: '78091cc2-592c-4488-8fed-876d8b9995cf',
  metadata: [],
  method: Models::Shared::Method::DEBIT_CARD,
  notes: 'Velum sequi sumptus acquiro totus cruciamentum conscendo dolor cruciamentum.',
  paid_at: DateTime.iso8601('2023-12-18T07:11:07.579Z'),
  status: Models::Shared::PropertyPaymentStatus::OTHER,
  total_amount: 4484.0,
  updated_at: DateTime.iso8601('2021-12-24T10:47:57.009Z')
), connection_id: '<id>')

unless res.property_payment.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `property_payment`                                                                                                                               | [Models::Shared::PropertyPayment](../../models/shared/propertypayment.md)                                                                        | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreatePropertyPaymentQueryParamFields](../../models/operations/createpropertypaymentqueryparamfields.md)>          | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreatePropertyPaymentResponse)](../../models/operations/createpropertypaymentresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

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
res = s.property.create_property_prospect(property_prospect: Models::Shared::PropertyProspect.new(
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
  id: '7ec43368-d69e-404c-bf75-adcd1994ee7a',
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
  updated_at: DateTime.iso8601('2026-11-20T14:04:56.339Z')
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

## create_property_quote

Creates a PropertyQuote. Provide the unified PropertyQuote fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyQuote.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createPropertyQuote" method="post" path="/property/{connection_id}/quote" example="property_quote" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.property.create_property_quote(property_quote: Models::Shared::PropertyQuote.new(
  adults: 1.0,
  children: 1.0,
  created_at: DateTime.iso8601('2020-12-18T19:14:11.415Z'),
  currency: 'USD',
  deposit_amount: 594.54,
  end_at: DateTime.iso8601('2027-01-09'),
  guests: 2.0,
  id: '6c3351bb-7a44-4a37-9f4e-42e126f1e0d5',
  line_items: [
    Models::Shared::PropertyLineitem.new(
      amount: 1665.0,
      description: '9 nights',
      is_mandatory: true,
      name: 'Accommodation',
      type: Models::Shared::PropertyLineitemType::BASE
    ),
    Models::Shared::PropertyLineitem.new(
      amount: 117.0,
      is_mandatory: true,
      name: 'Cleaning fee',
      type: Models::Shared::PropertyLineitemType::FEE
    ),
    Models::Shared::PropertyLineitem.new(
      amount: 199.8,
      is_mandatory: true,
      name: 'Lodging tax',
      type: Models::Shared::PropertyLineitemType::TAX
    ),
  ],
  start_at: DateTime.iso8601('2026-12-31'),
  total_amount: 1981.8
), connection_id: '<id>')

unless res.property_quote.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `property_quote`                                                                                                                                 | [Models::Shared::PropertyQuote](../../models/shared/propertyquote.md)                                                                            | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreatePropertyQuoteQueryParamFields](../../models/operations/createpropertyquotequeryparamfields.md)>              | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreatePropertyQuoteResponse)](../../models/operations/createpropertyquoteresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## create_property_reservation

Creates a PropertyReservation. Provide the unified PropertyReservation fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyReservation.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createPropertyReservation" method="post" path="/property/{connection_id}/reservation" example="property_reservation" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.property.create_property_reservation(property_reservation: Models::Shared::PropertyReservation.new(
  adults: 4.0,
  balance_amount: 2181.6,
  children: 2.0,
  confirmation_code: 'TDDQ88ZYCY',
  created_at: DateTime.iso8601('2022-06-03T01:40:03.655Z'),
  currency: 'USD',
  end_at: DateTime.iso8601('2022-10-06T17:17:08.838Z'),
  estimated_departure_time: '10:00',
  guest_email: 'mariam.metz@hotmail.com',
  guest_name: 'Mariam Metz',
  guests: 6.0,
  id: '1d7fba68-6c18-43bf-b0b8-5cd2f3eedc6a',
  line_items: [
    Models::Shared::PropertyLineitem.new(
      amount: 1980.0,
      description: '11 nights',
      is_mandatory: true,
      name: 'Accommodation',
      type: Models::Shared::PropertyLineitemType::BASE
    ),
    Models::Shared::PropertyLineitem.new(
      amount: 162.0,
      is_mandatory: true,
      name: 'Cleaning fee',
      type: Models::Shared::PropertyLineitemType::FEE
    ),
    Models::Shared::PropertyLineitem.new(
      amount: 237.6,
      is_mandatory: true,
      name: 'Lodging tax',
      type: Models::Shared::PropertyLineitemType::TAX
    ),
    Models::Shared::PropertyLineitem.new(
      amount: -198.0,
      is_mandatory: false,
      name: 'Weekly discount',
      type: Models::Shared::PropertyLineitemType::DISCOUNT
    ),
  ],
  metadata: [],
  nights: 11.0,
  notes: 'Volva quas trepide vae earum temptatio tertius dedico adfectus veniam.',
  paid_amount: 0.0,
  pets: 1.0,
  source: 'Vrbo',
  start_at: DateTime.iso8601('2022-09-25T17:17:08.838Z'),
  status: Models::Shared::PropertyReservationStatus::PENDING,
  total_amount: 2181.6,
  updated_at: DateTime.iso8601('2022-11-22T07:48:27.611Z'),
  web_url: 'https://winged-lox.name/'
), connection_id: '<id>')

unless res.property_reservation.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `property_reservation`                                                                                                                           | [Models::Shared::PropertyReservation](../../models/shared/propertyreservation.md)                                                                | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreatePropertyReservationQueryParamFields](../../models/operations/createpropertyreservationqueryparamfields.md)>  | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreatePropertyReservationResponse)](../../models/operations/createpropertyreservationresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## create_property_resident

Creates a PropertyResident. Provide the unified PropertyResident fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyResident.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createPropertyResident" method="post" path="/property/{connection_id}/resident" example="property_resident" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.property.create_property_resident(property_resident: Models::Shared::PropertyResident.new(
  balance_amount: 1150.0,
  created_at: DateTime.iso8601('2020-07-09T03:49:17.269Z'),
  currency: 'USD',
  emails: [
    Models::Shared::PropertyEmail.new(
      email: 'sallie.daniel@hotmail.com',
      type: Models::Shared::PropertyEmailType::HOME
    ),
  ],
  first_name: 'Sallie',
  id: '59d82bb8-0b14-4253-8d6a-0756dcefbe30',
  last_name: 'Daniel',
  metadata: [],
  move_in_at: DateTime.iso8601('2022-12-15T17:17:10.101Z'),
  name: 'Sallie Daniel',
  notes: 'Ait canto arguo optio ventus adiuvo odio abeo.',
  status: Models::Shared::PropertyResidentStatus::OTHER,
  telephones: [
    Models::Shared::PropertyTelephone.new(
      telephone: '+13365370073',
      type: Models::Shared::PropertyTelephoneType::MOBILE
    ),
  ],
  type: Models::Shared::PropertyResidentType::CO_RESIDENT,
  updated_at: DateTime.iso8601('2022-01-02T08:07:55.232Z')
), connection_id: '<id>')

unless res.property_resident.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `property_resident`                                                                                                                              | [Models::Shared::PropertyResident](../../models/shared/propertyresident.md)                                                                      | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreatePropertyResidentQueryParamFields](../../models/operations/createpropertyresidentqueryparamfields.md)>        | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreatePropertyResidentResponse)](../../models/operations/createpropertyresidentresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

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
res = s.property.create_property_unit(property_unit: Models::Shared::PropertyUnit.new(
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
  id: '78e886ff-4291-49f1-b209-0f5d51028826',
  image_urls: [],
  is_available: false,
  market_rent_amount: 3829.0,
  metadata: [],
  name: '1946',
  square_feet: 598.0,
  status: Models::Shared::PropertyUnitStatus::UNAVAILABLE,
  updated_at: DateTime.iso8601('2026-04-29T11:39:27.216Z')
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
res = s.property.create_property_workorder(property_workorder: Models::Shared::PropertyWorkorder.new(
  category: 'General',
  completed_at: DateTime.iso8601('2021-12-17T02:01:33.368Z'),
  cost_amount: 1363.0,
  created_at: DateTime.iso8601('2020-02-29T13:01:14.602Z'),
  currency: 'USD',
  description: 'Substantia confido accommodo verumtamen valetudo numquam.',
  due_at: DateTime.iso8601('2024-01-05T21:50:39.334Z'),
  id: '7a6bf3a7-7577-4f74-897e-e6a01cd65736',
  is_entry_permitted: false,
  metadata: [],
  name: 'Broken dishwasher',
  priority: Models::Shared::Priority::HIGH,
  scheduled_at: DateTime.iso8601('2024-01-02T03:43:37.840Z'),
  status: Models::Shared::PropertyWorkorderStatus::COMPLETED,
  updated_at: DateTime.iso8601('2020-11-29T15:37:04.378Z')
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

## get_analytics_property

Retrieves a single AnalyticsProperty by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getAnalyticsProperty" method="get" path="/analytics/{connection_id}/property/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.property.get_analytics_property(connection_id: '<id>', id: '<id>')

unless res.analytics_property.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Property                                                                                                                               |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetAnalyticsPropertyQueryParamFields](../../models/operations/getanalyticspropertyqueryparamfields.md)>            | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetAnalyticsPropertyResponse)](../../models/operations/getanalyticspropertyresponse.md)**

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
res = s.property.get_property_building(connection_id: '<id>', id: '<id>')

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

## get_property_charge

Retrieves a single PropertyCharge by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getPropertyCharge" method="get" path="/property/{connection_id}/charge/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.property.get_property_charge(connection_id: '<id>', id: '<id>')

unless res.property_charge.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Charge                                                                                                                                 |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetPropertyChargeQueryParamFields](../../models/operations/getpropertychargequeryparamfields.md)>                  | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetPropertyChargeResponse)](../../models/operations/getpropertychargeresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_property_conversation

Retrieves a single PropertyConversation by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getPropertyConversation" method="get" path="/property/{connection_id}/conversation/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.property.get_property_conversation(connection_id: '<id>', id: '<id>')

unless res.property_conversation.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Conversation                                                                                                                           |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetPropertyConversationQueryParamFields](../../models/operations/getpropertyconversationqueryparamfields.md)>      | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetPropertyConversationResponse)](../../models/operations/getpropertyconversationresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_property_guest

Retrieves a single PropertyGuest by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getPropertyGuest" method="get" path="/property/{connection_id}/guest/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.property.get_property_guest(connection_id: '<id>', id: '<id>')

unless res.property_guest.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Guest                                                                                                                                  |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetPropertyGuestQueryParamFields](../../models/operations/getpropertyguestqueryparamfields.md)>                    | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetPropertyGuestResponse)](../../models/operations/getpropertyguestresponse.md)**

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
res = s.property.get_property_lease(connection_id: '<id>', id: '<id>')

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
res = s.property.get_property_listing(connection_id: '<id>', id: '<id>')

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

## get_property_payment

Retrieves a single PropertyPayment by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getPropertyPayment" method="get" path="/property/{connection_id}/payment/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.property.get_property_payment(connection_id: '<id>', id: '<id>')

unless res.property_payment.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Payment                                                                                                                                |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetPropertyPaymentQueryParamFields](../../models/operations/getpropertypaymentqueryparamfields.md)>                | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetPropertyPaymentResponse)](../../models/operations/getpropertypaymentresponse.md)**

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
res = s.property.get_property_prospect(connection_id: '<id>', id: '<id>')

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

## get_property_rateplan

Retrieves a single PropertyRateplan by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getPropertyRateplan" method="get" path="/property/{connection_id}/rateplan/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.property.get_property_rateplan(connection_id: '<id>', id: '<id>')

unless res.property_rateplan.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Rateplan                                                                                                                               |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetPropertyRateplanQueryParamFields](../../models/operations/getpropertyrateplanqueryparamfields.md)>              | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetPropertyRateplanResponse)](../../models/operations/getpropertyrateplanresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_property_reservation

Retrieves a single PropertyReservation by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getPropertyReservation" method="get" path="/property/{connection_id}/reservation/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.property.get_property_reservation(connection_id: '<id>', id: '<id>')

unless res.property_reservation.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Reservation                                                                                                                            |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetPropertyReservationQueryParamFields](../../models/operations/getpropertyreservationqueryparamfields.md)>        | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetPropertyReservationResponse)](../../models/operations/getpropertyreservationresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_property_resident

Retrieves a single PropertyResident by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getPropertyResident" method="get" path="/property/{connection_id}/resident/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.property.get_property_resident(connection_id: '<id>', id: '<id>')

unless res.property_resident.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Resident                                                                                                                               |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetPropertyResidentQueryParamFields](../../models/operations/getpropertyresidentqueryparamfields.md)>              | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetPropertyResidentResponse)](../../models/operations/getpropertyresidentresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_property_review

Retrieves a single PropertyReview by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getPropertyReview" method="get" path="/property/{connection_id}/review/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.property.get_property_review(connection_id: '<id>', id: '<id>')

unless res.property_review.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Review                                                                                                                                 |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetPropertyReviewQueryParamFields](../../models/operations/getpropertyreviewqueryparamfields.md)>                  | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetPropertyReviewResponse)](../../models/operations/getpropertyreviewresponse.md)**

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
res = s.property.get_property_unit(connection_id: '<id>', id: '<id>')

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

## get_property_unittype

Retrieves a single PropertyUnittype by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getPropertyUnittype" method="get" path="/property/{connection_id}/unittype/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.property.get_property_unittype(connection_id: '<id>', id: '<id>')

unless res.property_unittype.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Unittype                                                                                                                               |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetPropertyUnittypeQueryParamFields](../../models/operations/getpropertyunittypequeryparamfields.md)>              | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetPropertyUnittypeResponse)](../../models/operations/getpropertyunittyperesponse.md)**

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
res = s.property.get_property_workorder(connection_id: '<id>', id: '<id>')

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

## list_analytics_properties

Returns a list of AnalyticsProperties. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listAnalyticsProperties" method="get" path="/analytics/{connection_id}/property" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListAnalyticsPropertiesRequest.new(
  connection_id: '<id>'
)
res = s.property.list_analytics_properties(request: req)

unless res.analytics_properties.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                       | Type                                                                                                            | Required                                                                                                        | Description                                                                                                     |
| --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                       | [Models::Operations::ListAnalyticsPropertiesRequest](../../models/operations/listanalyticspropertiesrequest.md) | :heavy_check_mark:                                                                                              | The request object to use for the request.                                                                      |

### Response

**[T.nilable(Models::Operations::ListAnalyticsPropertiesResponse)](../../models/operations/listanalyticspropertiesresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_property_availabilities

Returns a list of PropertyAvailabilities. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listPropertyAvailabilities" method="get" path="/property/{connection_id}/availability" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListPropertyAvailabilitiesRequest.new(
  connection_id: '<id>'
)
res = s.property.list_property_availabilities(request: req)

unless res.property_availabilities.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                             | Type                                                                                                                  | Required                                                                                                              | Description                                                                                                           |
| --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                             | [Models::Operations::ListPropertyAvailabilitiesRequest](../../models/operations/listpropertyavailabilitiesrequest.md) | :heavy_check_mark:                                                                                                    | The request object to use for the request.                                                                            |

### Response

**[T.nilable(Models::Operations::ListPropertyAvailabilitiesResponse)](../../models/operations/listpropertyavailabilitiesresponse.md)**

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
res = s.property.list_property_buildings(request: req)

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

## list_property_charges

Returns a list of PropertyCharges. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listPropertyCharges" method="get" path="/property/{connection_id}/charge" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListPropertyChargesRequest.new(
  connection_id: '<id>'
)
res = s.property.list_property_charges(request: req)

unless res.property_charges.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                               | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `request`                                                                                               | [Models::Operations::ListPropertyChargesRequest](../../models/operations/listpropertychargesrequest.md) | :heavy_check_mark:                                                                                      | The request object to use for the request.                                                              |

### Response

**[T.nilable(Models::Operations::ListPropertyChargesResponse)](../../models/operations/listpropertychargesresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_property_conversations

Returns a list of PropertyConversations. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listPropertyConversations" method="get" path="/property/{connection_id}/conversation" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListPropertyConversationsRequest.new(
  connection_id: '<id>'
)
res = s.property.list_property_conversations(request: req)

unless res.property_conversations.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                           | Type                                                                                                                | Required                                                                                                            | Description                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                           | [Models::Operations::ListPropertyConversationsRequest](../../models/operations/listpropertyconversationsrequest.md) | :heavy_check_mark:                                                                                                  | The request object to use for the request.                                                                          |

### Response

**[T.nilable(Models::Operations::ListPropertyConversationsResponse)](../../models/operations/listpropertyconversationsresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_property_guests

Returns a list of PropertyGuests. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listPropertyGuests" method="get" path="/property/{connection_id}/guest" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListPropertyGuestsRequest.new(
  connection_id: '<id>'
)
res = s.property.list_property_guests(request: req)

unless res.property_guests.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                             | Type                                                                                                  | Required                                                                                              | Description                                                                                           |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `request`                                                                                             | [Models::Operations::ListPropertyGuestsRequest](../../models/operations/listpropertyguestsrequest.md) | :heavy_check_mark:                                                                                    | The request object to use for the request.                                                            |

### Response

**[T.nilable(Models::Operations::ListPropertyGuestsResponse)](../../models/operations/listpropertyguestsresponse.md)**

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
res = s.property.list_property_leases(request: req)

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
res = s.property.list_property_listings(request: req)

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

## list_property_payments

Returns a list of PropertyPayments. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listPropertyPayments" method="get" path="/property/{connection_id}/payment" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListPropertyPaymentsRequest.new(
  connection_id: '<id>'
)
res = s.property.list_property_payments(request: req)

unless res.property_payments.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                 | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                 | [Models::Operations::ListPropertyPaymentsRequest](../../models/operations/listpropertypaymentsrequest.md) | :heavy_check_mark:                                                                                        | The request object to use for the request.                                                                |

### Response

**[T.nilable(Models::Operations::ListPropertyPaymentsResponse)](../../models/operations/listpropertypaymentsresponse.md)**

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
res = s.property.list_property_prospects(request: req)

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

## list_property_rateplans

Returns a list of PropertyRateplans. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listPropertyRateplans" method="get" path="/property/{connection_id}/rateplan" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListPropertyRateplansRequest.new(
  connection_id: '<id>'
)
res = s.property.list_property_rateplans(request: req)

unless res.property_rateplans.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                   | [Models::Operations::ListPropertyRateplansRequest](../../models/operations/listpropertyrateplansrequest.md) | :heavy_check_mark:                                                                                          | The request object to use for the request.                                                                  |

### Response

**[T.nilable(Models::Operations::ListPropertyRateplansResponse)](../../models/operations/listpropertyrateplansresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_property_reservations

Returns a list of PropertyReservations. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listPropertyReservations" method="get" path="/property/{connection_id}/reservation" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListPropertyReservationsRequest.new(
  connection_id: '<id>'
)
res = s.property.list_property_reservations(request: req)

unless res.property_reservations.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                         | Type                                                                                                              | Required                                                                                                          | Description                                                                                                       |
| ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                         | [Models::Operations::ListPropertyReservationsRequest](../../models/operations/listpropertyreservationsrequest.md) | :heavy_check_mark:                                                                                                | The request object to use for the request.                                                                        |

### Response

**[T.nilable(Models::Operations::ListPropertyReservationsResponse)](../../models/operations/listpropertyreservationsresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_property_residents

Returns a list of PropertyResidents. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listPropertyResidents" method="get" path="/property/{connection_id}/resident" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListPropertyResidentsRequest.new(
  connection_id: '<id>'
)
res = s.property.list_property_residents(request: req)

unless res.property_residents.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                   | [Models::Operations::ListPropertyResidentsRequest](../../models/operations/listpropertyresidentsrequest.md) | :heavy_check_mark:                                                                                          | The request object to use for the request.                                                                  |

### Response

**[T.nilable(Models::Operations::ListPropertyResidentsResponse)](../../models/operations/listpropertyresidentsresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_property_reviews

Returns a list of PropertyReviews. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listPropertyReviews" method="get" path="/property/{connection_id}/review" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListPropertyReviewsRequest.new(
  connection_id: '<id>'
)
res = s.property.list_property_reviews(request: req)

unless res.property_reviews.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                               | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `request`                                                                                               | [Models::Operations::ListPropertyReviewsRequest](../../models/operations/listpropertyreviewsrequest.md) | :heavy_check_mark:                                                                                      | The request object to use for the request.                                                              |

### Response

**[T.nilable(Models::Operations::ListPropertyReviewsResponse)](../../models/operations/listpropertyreviewsresponse.md)**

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
res = s.property.list_property_units(request: req)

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

## list_property_unittypes

Returns a list of PropertyUnittypes. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listPropertyUnittypes" method="get" path="/property/{connection_id}/unittype" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListPropertyUnittypesRequest.new(
  connection_id: '<id>'
)
res = s.property.list_property_unittypes(request: req)

unless res.property_unittypes.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                   | [Models::Operations::ListPropertyUnittypesRequest](../../models/operations/listpropertyunittypesrequest.md) | :heavy_check_mark:                                                                                          | The request object to use for the request.                                                                  |

### Response

**[T.nilable(Models::Operations::ListPropertyUnittypesResponse)](../../models/operations/listpropertyunittypesresponse.md)**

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
res = s.property.list_property_workorders(request: req)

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

## patch_analytics_property

Updates the AnalyticsProperty identified by `id`. Provide the unified AnalyticsProperty fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchAnalyticsProperty" method="patch" path="/analytics/{connection_id}/property/{id}" example="analytics_property" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchAnalyticsPropertyRequest.new(
  analytics_property: Models::Shared::AnalyticsProperty.new(
    created_at: DateTime.iso8601('2021-09-05T19:04:58.430Z'),
    currency: 'USD',
    id: 'a08038a5-f85d-43ed-95fa-7e09ffb99bf8',
    name: 'Graham - Glover',
    timezone: 'UTC',
    updated_at: DateTime.iso8601('2021-09-15T04:05:27.512Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.property.patch_analytics_property(request: req)

unless res.analytics_property.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                     | Type                                                                                                          | Required                                                                                                      | Description                                                                                                   |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                     | [Models::Operations::PatchAnalyticsPropertyRequest](../../models/operations/patchanalyticspropertyrequest.md) | :heavy_check_mark:                                                                                            | The request object to use for the request.                                                                    |

### Response

**[T.nilable(Models::Operations::PatchAnalyticsPropertyResponse)](../../models/operations/patchanalyticspropertyresponse.md)**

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
res = s.property.patch_property_building(request: req)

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

## patch_property_charge

Updates the PropertyCharge identified by `id`. Provide the unified PropertyCharge fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchPropertyCharge" method="patch" path="/property/{connection_id}/charge/{id}" example="property_charge" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchPropertyChargeRequest.new(
  property_charge: Models::Shared::PropertyCharge.new(
    balance_amount: 2174.0,
    created_at: DateTime.iso8601('2020-02-13T15:06:35.052Z'),
    currency: 'USD',
    due_at: DateTime.iso8601('2023-06-13T08:54:02.758Z'),
    id: '9a9722a3-c455-477b-979c-4a418b6448f9',
    is_recurring: true,
    metadata: [],
    name: 'Rent',
    posted_at: DateTime.iso8601('2023-06-13T08:54:02.758Z'),
    total_amount: 2174.0,
    type: Models::Shared::PropertyChargeType::RENT,
    updated_at: DateTime.iso8601('2021-08-09T13:34:54.586Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.property.patch_property_charge(request: req)

unless res.property_charge.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                               | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `request`                                                                                               | [Models::Operations::PatchPropertyChargeRequest](../../models/operations/patchpropertychargerequest.md) | :heavy_check_mark:                                                                                      | The request object to use for the request.                                                              |

### Response

**[T.nilable(Models::Operations::PatchPropertyChargeResponse)](../../models/operations/patchpropertychargeresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_property_guest

Updates the PropertyGuest identified by `id`. Provide the unified PropertyGuest fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchPropertyGuest" method="patch" path="/property/{connection_id}/guest/{id}" example="property_guest" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchPropertyGuestRequest.new(
  property_guest: Models::Shared::PropertyGuest.new(
    address: Models::Shared::PropertyPropertyGuestAddress.new(
      address1: '5781 Jules Rest',
      city: 'Brandiborough',
      country: 'Uruguay',
      country_code: 'IS',
      postal_code: '29167',
      region: 'Mississippi'
    ),
    company_name: 'Hettinger - Lockman',
    created_at: DateTime.iso8601('2021-10-17T05:59:05.070Z'),
    emails: [
      Models::Shared::PropertyEmail.new(
        email: 'ed.pacocha@icloud.com',
        type: Models::Shared::PropertyEmailType::HOME
      ),
    ],
    first_name: 'Ed',
    id: 'db1dc1db-35cb-42cd-b9ac-a2ba534e648b',
    image_url: 'https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/48.jpg',
    language: 'es',
    last_name: 'Pacocha',
    metadata: [],
    name: 'Ed Pacocha',
    nationality: 'AW',
    notes: 'Officia cinis corrumpo conspergo delibero contra bos repellat.',
    telephones: [
      Models::Shared::PropertyTelephone.new(
        telephone: '+14843285877',
        type: Models::Shared::PropertyTelephoneType::MOBILE
      ),
    ],
    updated_at: DateTime.iso8601('2025-08-14T11:19:48.806Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.property.patch_property_guest(request: req)

unless res.property_guest.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                             | Type                                                                                                  | Required                                                                                              | Description                                                                                           |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `request`                                                                                             | [Models::Operations::PatchPropertyGuestRequest](../../models/operations/patchpropertyguestrequest.md) | :heavy_check_mark:                                                                                    | The request object to use for the request.                                                            |

### Response

**[T.nilable(Models::Operations::PatchPropertyGuestResponse)](../../models/operations/patchpropertyguestresponse.md)**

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
    id: '0e77e12f-5a4d-4c4d-9c14-fa5e7b3505e0',
    is_month_to_month: true,
    metadata: [],
    move_in_at: DateTime.iso8601('2022-10-11T17:49:50.467Z'),
    notes: 'Ascisco aliquam vulariter brevis amissio.',
    rent_amount: 974.0,
    start_at: DateTime.iso8601('2022-10-11T17:49:50.467Z'),
    status: Models::Shared::PropertyLeaseStatus::ACTIVE,
    updated_at: DateTime.iso8601('2024-01-27T20:20:49.910Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.property.patch_property_lease(request: req)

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
    id: '8e17be2b-f93c-42df-8d9b-6b2623efc30f',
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
    updated_at: DateTime.iso8601('2026-11-01T07:40:44.813Z'),
    web_url: 'https://oval-junior.info'
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.property.patch_property_listing(request: req)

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

## patch_property_payment

Updates the PropertyPayment identified by `id`. Provide the unified PropertyPayment fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchPropertyPayment" method="patch" path="/property/{connection_id}/payment/{id}" example="property_payment" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchPropertyPaymentRequest.new(
  property_payment: Models::Shared::PropertyPayment.new(
    created_at: DateTime.iso8601('2021-04-12T17:20:54.352Z'),
    currency: 'USD',
    id: '8742f974-4cc1-499d-b114-68cb9003d408',
    metadata: [],
    method: Models::Shared::Method::DEBIT_CARD,
    notes: 'Velum sequi sumptus acquiro totus cruciamentum conscendo dolor cruciamentum.',
    paid_at: DateTime.iso8601('2023-12-18T07:11:07.579Z'),
    status: Models::Shared::PropertyPaymentStatus::OTHER,
    total_amount: 4484.0,
    updated_at: DateTime.iso8601('2021-12-24T10:47:57.010Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.property.patch_property_payment(request: req)

unless res.property_payment.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                 | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                 | [Models::Operations::PatchPropertyPaymentRequest](../../models/operations/patchpropertypaymentrequest.md) | :heavy_check_mark:                                                                                        | The request object to use for the request.                                                                |

### Response

**[T.nilable(Models::Operations::PatchPropertyPaymentResponse)](../../models/operations/patchpropertypaymentresponse.md)**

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
    id: 'c1fd5abf-443e-4af7-9ddd-bc3980136704',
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
    updated_at: DateTime.iso8601('2026-11-20T14:04:56.346Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.property.patch_property_prospect(request: req)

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

## patch_property_reservation

Updates the PropertyReservation identified by `id`. Provide the unified PropertyReservation fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchPropertyReservation" method="patch" path="/property/{connection_id}/reservation/{id}" example="property_reservation" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchPropertyReservationRequest.new(
  property_reservation: Models::Shared::PropertyReservation.new(
    adults: 4.0,
    balance_amount: 2181.6,
    children: 2.0,
    confirmation_code: 'TDDQ88ZYCY',
    created_at: DateTime.iso8601('2022-06-03T01:40:03.655Z'),
    currency: 'USD',
    end_at: DateTime.iso8601('2022-10-06T17:17:08.838Z'),
    estimated_departure_time: '10:00',
    guest_email: 'mariam.metz@hotmail.com',
    guest_name: 'Mariam Metz',
    guests: 6.0,
    id: 'a636f5e8-e7b7-4a11-b77c-d19458673647',
    line_items: [
      Models::Shared::PropertyLineitem.new(
        amount: 1980.0,
        description: '11 nights',
        is_mandatory: true,
        name: 'Accommodation',
        type: Models::Shared::PropertyLineitemType::BASE
      ),
      Models::Shared::PropertyLineitem.new(
        amount: 162.0,
        is_mandatory: true,
        name: 'Cleaning fee',
        type: Models::Shared::PropertyLineitemType::FEE
      ),
      Models::Shared::PropertyLineitem.new(
        amount: 237.6,
        is_mandatory: true,
        name: 'Lodging tax',
        type: Models::Shared::PropertyLineitemType::TAX
      ),
      Models::Shared::PropertyLineitem.new(
        amount: -198.0,
        is_mandatory: false,
        name: 'Weekly discount',
        type: Models::Shared::PropertyLineitemType::DISCOUNT
      ),
    ],
    metadata: [],
    nights: 11.0,
    notes: 'Volva quas trepide vae earum temptatio tertius dedico adfectus veniam.',
    paid_amount: 0.0,
    pets: 1.0,
    source: 'Vrbo',
    start_at: DateTime.iso8601('2022-09-25T17:17:08.838Z'),
    status: Models::Shared::PropertyReservationStatus::PENDING,
    total_amount: 2181.6,
    updated_at: DateTime.iso8601('2022-11-22T07:48:27.612Z'),
    web_url: 'https://winged-lox.name/'
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.property.patch_property_reservation(request: req)

unless res.property_reservation.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                         | Type                                                                                                              | Required                                                                                                          | Description                                                                                                       |
| ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                         | [Models::Operations::PatchPropertyReservationRequest](../../models/operations/patchpropertyreservationrequest.md) | :heavy_check_mark:                                                                                                | The request object to use for the request.                                                                        |

### Response

**[T.nilable(Models::Operations::PatchPropertyReservationResponse)](../../models/operations/patchpropertyreservationresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_property_resident

Updates the PropertyResident identified by `id`. Provide the unified PropertyResident fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchPropertyResident" method="patch" path="/property/{connection_id}/resident/{id}" example="property_resident" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchPropertyResidentRequest.new(
  property_resident: Models::Shared::PropertyResident.new(
    balance_amount: 1150.0,
    created_at: DateTime.iso8601('2020-07-09T03:49:17.269Z'),
    currency: 'USD',
    emails: [
      Models::Shared::PropertyEmail.new(
        email: 'sallie.daniel@hotmail.com',
        type: Models::Shared::PropertyEmailType::HOME
      ),
    ],
    first_name: 'Sallie',
    id: '0a71995c-a1fb-495e-846a-d45383e06d35',
    last_name: 'Daniel',
    metadata: [],
    move_in_at: DateTime.iso8601('2022-12-15T17:17:10.101Z'),
    name: 'Sallie Daniel',
    notes: 'Ait canto arguo optio ventus adiuvo odio abeo.',
    status: Models::Shared::PropertyResidentStatus::OTHER,
    telephones: [
      Models::Shared::PropertyTelephone.new(
        telephone: '+13365370073',
        type: Models::Shared::PropertyTelephoneType::MOBILE
      ),
    ],
    type: Models::Shared::PropertyResidentType::CO_RESIDENT,
    updated_at: DateTime.iso8601('2022-01-02T08:07:55.235Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.property.patch_property_resident(request: req)

unless res.property_resident.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                   | [Models::Operations::PatchPropertyResidentRequest](../../models/operations/patchpropertyresidentrequest.md) | :heavy_check_mark:                                                                                          | The request object to use for the request.                                                                  |

### Response

**[T.nilable(Models::Operations::PatchPropertyResidentResponse)](../../models/operations/patchpropertyresidentresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_property_review

Updates the PropertyReview identified by `id`. Provide the unified PropertyReview fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchPropertyReview" method="patch" path="/property/{connection_id}/review/{id}" example="property_review" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchPropertyReviewRequest.new(
  property_review: Models::Shared::PropertyReview.new(
    author_name: 'Hilma Volkman',
    category_ratings: [
      Models::Shared::PropertyCategoryrating.new(
        category: Models::Shared::PropertyCategoryratingCategory::CLEANLINESS,
        comment: 'Sum blanditiis terreo adinventitias capitulus dolorem verus studio voluptates temperantia.',
        rating: 5.0
      ),
      Models::Shared::PropertyCategoryrating.new(
        category: Models::Shared::PropertyCategoryratingCategory::ACCURACY,
        comment: 'Avarus caelum curvo utor odit arcesso quisquam.',
        rating: 4.0
      ),
      Models::Shared::PropertyCategoryrating.new(
        category: Models::Shared::PropertyCategoryratingCategory::COMMUNICATION,
        rating: 1.0
      ),
      Models::Shared::PropertyCategoryrating.new(
        category: Models::Shared::PropertyCategoryratingCategory::CHECKIN,
        rating: 1.0
      ),
      Models::Shared::PropertyCategoryrating.new(
        category: Models::Shared::PropertyCategoryratingCategory::LOCATION,
        rating: 2.0
      ),
      Models::Shared::PropertyCategoryrating.new(
        category: Models::Shared::PropertyCategoryratingCategory::VALUE,
        comment: 'Iusto artificiose odit nemo sui.',
        rating: 5.0
      ),
    ],
    content: 'Attonbitus comitatus auditor. Tergo nostrum deleo vomica comprehendo tertius summopere. Apparatus incidunt tabula pauci confido colo fugiat umquam perferendis amitto.',
    created_at: DateTime.iso8601('2022-10-17T11:17:07.682Z'),
    id: 'c39c3201-5fdc-4d29-bfef-f5929d7ab9d8',
    is_public: true,
    metadata: [],
    private_feedback: 'Patria stella magni.',
    rating: 3.0,
    source: 'Airbnb',
    updated_at: DateTime.iso8601('2026-04-06T11:14:15.104Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.property.patch_property_review(request: req)

unless res.property_review.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                               | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `request`                                                                                               | [Models::Operations::PatchPropertyReviewRequest](../../models/operations/patchpropertyreviewrequest.md) | :heavy_check_mark:                                                                                      | The request object to use for the request.                                                              |

### Response

**[T.nilable(Models::Operations::PatchPropertyReviewResponse)](../../models/operations/patchpropertyreviewresponse.md)**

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
    id: '7cd27031-0132-4b03-9cbf-58fd7d4b8cf0',
    image_urls: [],
    is_available: false,
    market_rent_amount: 3829.0,
    metadata: [],
    name: '1946',
    square_feet: 598.0,
    status: Models::Shared::PropertyUnitStatus::UNAVAILABLE,
    updated_at: DateTime.iso8601('2026-04-29T11:39:27.225Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.property.patch_property_unit(request: req)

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
    completed_at: DateTime.iso8601('2021-12-17T02:01:33.369Z'),
    cost_amount: 1363.0,
    created_at: DateTime.iso8601('2020-02-29T13:01:14.602Z'),
    currency: 'USD',
    description: 'Substantia confido accommodo verumtamen valetudo numquam.',
    due_at: DateTime.iso8601('2024-01-05T21:50:39.334Z'),
    id: '10bdc378-b215-44b7-917d-dffc5abf82ad',
    is_entry_permitted: false,
    metadata: [],
    name: 'Broken dishwasher',
    priority: Models::Shared::Priority::HIGH,
    scheduled_at: DateTime.iso8601('2024-01-02T03:43:37.840Z'),
    status: Models::Shared::PropertyWorkorderStatus::COMPLETED,
    updated_at: DateTime.iso8601('2020-11-29T15:37:04.378Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.property.patch_property_workorder(request: req)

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

## remove_analytics_property

Deletes the AnalyticsProperty identified by `id`.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removeAnalyticsProperty" method="delete" path="/analytics/{connection_id}/property/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.property.remove_analytics_property(connection_id: '<id>', id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                                          | Required                                                                                                                                                                                                                                      | Description                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connection_id`                                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the connection                                                                                                                                                                                                                          |
| `id`                                                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the Property                                                                                                                                                                                                                            |
| `notify`                                                                                                                                                                                                                                      | *T.nilable(T::Boolean)*                                                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                            | Whether to notify the people or systems attached to this resource (e.g. a calendar event's attendees) about its deletion. Only applies where the integration supports it; ignored otherwise. When omitted, the integration's default applies. |

### Response

**[T.nilable(Models::Operations::RemoveAnalyticsPropertyResponse)](../../models/operations/removeanalyticspropertyresponse.md)**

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
res = s.property.remove_property_building(connection_id: '<id>', id: '<id>')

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

## remove_property_charge

Deletes the PropertyCharge identified by `id`.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removePropertyCharge" method="delete" path="/property/{connection_id}/charge/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.property.remove_property_charge(connection_id: '<id>', id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                                          | Required                                                                                                                                                                                                                                      | Description                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connection_id`                                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the connection                                                                                                                                                                                                                          |
| `id`                                                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the Charge                                                                                                                                                                                                                              |
| `notify`                                                                                                                                                                                                                                      | *T.nilable(T::Boolean)*                                                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                            | Whether to notify the people or systems attached to this resource (e.g. a calendar event's attendees) about its deletion. Only applies where the integration supports it; ignored otherwise. When omitted, the integration's default applies. |

### Response

**[T.nilable(Models::Operations::RemovePropertyChargeResponse)](../../models/operations/removepropertychargeresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## remove_property_guest

Deletes the PropertyGuest identified by `id`.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removePropertyGuest" method="delete" path="/property/{connection_id}/guest/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.property.remove_property_guest(connection_id: '<id>', id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                                          | Required                                                                                                                                                                                                                                      | Description                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connection_id`                                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the connection                                                                                                                                                                                                                          |
| `id`                                                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the Guest                                                                                                                                                                                                                               |
| `notify`                                                                                                                                                                                                                                      | *T.nilable(T::Boolean)*                                                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                            | Whether to notify the people or systems attached to this resource (e.g. a calendar event's attendees) about its deletion. Only applies where the integration supports it; ignored otherwise. When omitted, the integration's default applies. |

### Response

**[T.nilable(Models::Operations::RemovePropertyGuestResponse)](../../models/operations/removepropertyguestresponse.md)**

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
res = s.property.remove_property_lease(connection_id: '<id>', id: '<id>')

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
res = s.property.remove_property_listing(connection_id: '<id>', id: '<id>')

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

## remove_property_payment

Deletes the PropertyPayment identified by `id`.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removePropertyPayment" method="delete" path="/property/{connection_id}/payment/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.property.remove_property_payment(connection_id: '<id>', id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                                          | Required                                                                                                                                                                                                                                      | Description                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connection_id`                                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the connection                                                                                                                                                                                                                          |
| `id`                                                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the Payment                                                                                                                                                                                                                             |
| `notify`                                                                                                                                                                                                                                      | *T.nilable(T::Boolean)*                                                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                            | Whether to notify the people or systems attached to this resource (e.g. a calendar event's attendees) about its deletion. Only applies where the integration supports it; ignored otherwise. When omitted, the integration's default applies. |

### Response

**[T.nilable(Models::Operations::RemovePropertyPaymentResponse)](../../models/operations/removepropertypaymentresponse.md)**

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
res = s.property.remove_property_prospect(connection_id: '<id>', id: '<id>')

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

## remove_property_reservation

Deletes the PropertyReservation identified by `id`.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removePropertyReservation" method="delete" path="/property/{connection_id}/reservation/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.property.remove_property_reservation(connection_id: '<id>', id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                                          | Required                                                                                                                                                                                                                                      | Description                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connection_id`                                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the connection                                                                                                                                                                                                                          |
| `id`                                                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the Reservation                                                                                                                                                                                                                         |
| `notify`                                                                                                                                                                                                                                      | *T.nilable(T::Boolean)*                                                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                            | Whether to notify the people or systems attached to this resource (e.g. a calendar event's attendees) about its deletion. Only applies where the integration supports it; ignored otherwise. When omitted, the integration's default applies. |

### Response

**[T.nilable(Models::Operations::RemovePropertyReservationResponse)](../../models/operations/removepropertyreservationresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## remove_property_resident

Deletes the PropertyResident identified by `id`.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removePropertyResident" method="delete" path="/property/{connection_id}/resident/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.property.remove_property_resident(connection_id: '<id>', id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                                          | Required                                                                                                                                                                                                                                      | Description                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connection_id`                                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the connection                                                                                                                                                                                                                          |
| `id`                                                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the Resident                                                                                                                                                                                                                            |
| `notify`                                                                                                                                                                                                                                      | *T.nilable(T::Boolean)*                                                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                            | Whether to notify the people or systems attached to this resource (e.g. a calendar event's attendees) about its deletion. Only applies where the integration supports it; ignored otherwise. When omitted, the integration's default applies. |

### Response

**[T.nilable(Models::Operations::RemovePropertyResidentResponse)](../../models/operations/removepropertyresidentresponse.md)**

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
res = s.property.remove_property_unit(connection_id: '<id>', id: '<id>')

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
res = s.property.remove_property_workorder(connection_id: '<id>', id: '<id>')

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

## update_analytics_property

Updates the AnalyticsProperty identified by `id`. Provide the unified AnalyticsProperty fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateAnalyticsProperty" method="put" path="/analytics/{connection_id}/property/{id}" example="analytics_property" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdateAnalyticsPropertyRequest.new(
  analytics_property: Models::Shared::AnalyticsProperty.new(
    created_at: DateTime.iso8601('2021-09-05T19:04:58.430Z'),
    currency: 'USD',
    id: 'a08038a5-f85d-43ed-95fa-7e09ffb99bf8',
    name: 'Graham - Glover',
    timezone: 'UTC',
    updated_at: DateTime.iso8601('2021-09-15T04:05:27.512Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.property.update_analytics_property(request: req)

unless res.analytics_property.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                       | Type                                                                                                            | Required                                                                                                        | Description                                                                                                     |
| --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                       | [Models::Operations::UpdateAnalyticsPropertyRequest](../../models/operations/updateanalyticspropertyrequest.md) | :heavy_check_mark:                                                                                              | The request object to use for the request.                                                                      |

### Response

**[T.nilable(Models::Operations::UpdateAnalyticsPropertyResponse)](../../models/operations/updateanalyticspropertyresponse.md)**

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
res = s.property.update_property_building(request: req)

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

## update_property_charge

Updates the PropertyCharge identified by `id`. Provide the unified PropertyCharge fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updatePropertyCharge" method="put" path="/property/{connection_id}/charge/{id}" example="property_charge" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdatePropertyChargeRequest.new(
  property_charge: Models::Shared::PropertyCharge.new(
    balance_amount: 2174.0,
    created_at: DateTime.iso8601('2020-02-13T15:06:35.052Z'),
    currency: 'USD',
    due_at: DateTime.iso8601('2023-06-13T08:54:02.758Z'),
    id: '9a9722a3-c455-477b-979c-4a418b6448f9',
    is_recurring: true,
    metadata: [],
    name: 'Rent',
    posted_at: DateTime.iso8601('2023-06-13T08:54:02.758Z'),
    total_amount: 2174.0,
    type: Models::Shared::PropertyChargeType::RENT,
    updated_at: DateTime.iso8601('2021-08-09T13:34:54.586Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.property.update_property_charge(request: req)

unless res.property_charge.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                 | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                 | [Models::Operations::UpdatePropertyChargeRequest](../../models/operations/updatepropertychargerequest.md) | :heavy_check_mark:                                                                                        | The request object to use for the request.                                                                |

### Response

**[T.nilable(Models::Operations::UpdatePropertyChargeResponse)](../../models/operations/updatepropertychargeresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_property_guest

Updates the PropertyGuest identified by `id`. Provide the unified PropertyGuest fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updatePropertyGuest" method="put" path="/property/{connection_id}/guest/{id}" example="property_guest" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdatePropertyGuestRequest.new(
  property_guest: Models::Shared::PropertyGuest.new(
    address: Models::Shared::PropertyPropertyGuestAddress.new(
      address1: '5781 Jules Rest',
      city: 'Brandiborough',
      country: 'Uruguay',
      country_code: 'IS',
      postal_code: '29167',
      region: 'Mississippi'
    ),
    company_name: 'Hettinger - Lockman',
    created_at: DateTime.iso8601('2021-10-17T05:59:05.070Z'),
    emails: [
      Models::Shared::PropertyEmail.new(
        email: 'ed.pacocha@icloud.com',
        type: Models::Shared::PropertyEmailType::HOME
      ),
    ],
    first_name: 'Ed',
    id: 'db1dc1db-35cb-42cd-b9ac-a2ba534e648b',
    image_url: 'https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/48.jpg',
    language: 'es',
    last_name: 'Pacocha',
    metadata: [],
    name: 'Ed Pacocha',
    nationality: 'AW',
    notes: 'Officia cinis corrumpo conspergo delibero contra bos repellat.',
    telephones: [
      Models::Shared::PropertyTelephone.new(
        telephone: '+14843285877',
        type: Models::Shared::PropertyTelephoneType::MOBILE
      ),
    ],
    updated_at: DateTime.iso8601('2025-08-14T11:19:48.806Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.property.update_property_guest(request: req)

unless res.property_guest.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                               | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `request`                                                                                               | [Models::Operations::UpdatePropertyGuestRequest](../../models/operations/updatepropertyguestrequest.md) | :heavy_check_mark:                                                                                      | The request object to use for the request.                                                              |

### Response

**[T.nilable(Models::Operations::UpdatePropertyGuestResponse)](../../models/operations/updatepropertyguestresponse.md)**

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
    id: '0e77e12f-5a4d-4c4d-9c14-fa5e7b3505e0',
    is_month_to_month: true,
    metadata: [],
    move_in_at: DateTime.iso8601('2022-10-11T17:49:50.467Z'),
    notes: 'Ascisco aliquam vulariter brevis amissio.',
    rent_amount: 974.0,
    start_at: DateTime.iso8601('2022-10-11T17:49:50.467Z'),
    status: Models::Shared::PropertyLeaseStatus::ACTIVE,
    updated_at: DateTime.iso8601('2024-01-27T20:20:49.910Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.property.update_property_lease(request: req)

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
    id: '8e17be2b-f93c-42df-8d9b-6b2623efc30f',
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
    updated_at: DateTime.iso8601('2026-11-01T07:40:44.813Z'),
    web_url: 'https://oval-junior.info'
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.property.update_property_listing(request: req)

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

## update_property_payment

Updates the PropertyPayment identified by `id`. Provide the unified PropertyPayment fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updatePropertyPayment" method="put" path="/property/{connection_id}/payment/{id}" example="property_payment" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdatePropertyPaymentRequest.new(
  property_payment: Models::Shared::PropertyPayment.new(
    created_at: DateTime.iso8601('2021-04-12T17:20:54.352Z'),
    currency: 'USD',
    id: '8742f974-4cc1-499d-b114-68cb9003d408',
    metadata: [],
    method: Models::Shared::Method::DEBIT_CARD,
    notes: 'Velum sequi sumptus acquiro totus cruciamentum conscendo dolor cruciamentum.',
    paid_at: DateTime.iso8601('2023-12-18T07:11:07.579Z'),
    status: Models::Shared::PropertyPaymentStatus::OTHER,
    total_amount: 4484.0,
    updated_at: DateTime.iso8601('2021-12-24T10:47:57.010Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.property.update_property_payment(request: req)

unless res.property_payment.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                   | [Models::Operations::UpdatePropertyPaymentRequest](../../models/operations/updatepropertypaymentrequest.md) | :heavy_check_mark:                                                                                          | The request object to use for the request.                                                                  |

### Response

**[T.nilable(Models::Operations::UpdatePropertyPaymentResponse)](../../models/operations/updatepropertypaymentresponse.md)**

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
    id: 'c1fd5abf-443e-4af7-9ddd-bc3980136704',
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
    updated_at: DateTime.iso8601('2026-11-20T14:04:56.346Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.property.update_property_prospect(request: req)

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

## update_property_reservation

Updates the PropertyReservation identified by `id`. Provide the unified PropertyReservation fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updatePropertyReservation" method="put" path="/property/{connection_id}/reservation/{id}" example="property_reservation" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdatePropertyReservationRequest.new(
  property_reservation: Models::Shared::PropertyReservation.new(
    adults: 4.0,
    balance_amount: 2181.6,
    children: 2.0,
    confirmation_code: 'TDDQ88ZYCY',
    created_at: DateTime.iso8601('2022-06-03T01:40:03.655Z'),
    currency: 'USD',
    end_at: DateTime.iso8601('2022-10-06T17:17:08.838Z'),
    estimated_departure_time: '10:00',
    guest_email: 'mariam.metz@hotmail.com',
    guest_name: 'Mariam Metz',
    guests: 6.0,
    id: 'a636f5e8-e7b7-4a11-b77c-d19458673647',
    line_items: [
      Models::Shared::PropertyLineitem.new(
        amount: 1980.0,
        description: '11 nights',
        is_mandatory: true,
        name: 'Accommodation',
        type: Models::Shared::PropertyLineitemType::BASE
      ),
      Models::Shared::PropertyLineitem.new(
        amount: 162.0,
        is_mandatory: true,
        name: 'Cleaning fee',
        type: Models::Shared::PropertyLineitemType::FEE
      ),
      Models::Shared::PropertyLineitem.new(
        amount: 237.6,
        is_mandatory: true,
        name: 'Lodging tax',
        type: Models::Shared::PropertyLineitemType::TAX
      ),
      Models::Shared::PropertyLineitem.new(
        amount: -198.0,
        is_mandatory: false,
        name: 'Weekly discount',
        type: Models::Shared::PropertyLineitemType::DISCOUNT
      ),
    ],
    metadata: [],
    nights: 11.0,
    notes: 'Volva quas trepide vae earum temptatio tertius dedico adfectus veniam.',
    paid_amount: 0.0,
    pets: 1.0,
    source: 'Vrbo',
    start_at: DateTime.iso8601('2022-09-25T17:17:08.838Z'),
    status: Models::Shared::PropertyReservationStatus::PENDING,
    total_amount: 2181.6,
    updated_at: DateTime.iso8601('2022-11-22T07:48:27.612Z'),
    web_url: 'https://winged-lox.name/'
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.property.update_property_reservation(request: req)

unless res.property_reservation.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                           | Type                                                                                                                | Required                                                                                                            | Description                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                           | [Models::Operations::UpdatePropertyReservationRequest](../../models/operations/updatepropertyreservationrequest.md) | :heavy_check_mark:                                                                                                  | The request object to use for the request.                                                                          |

### Response

**[T.nilable(Models::Operations::UpdatePropertyReservationResponse)](../../models/operations/updatepropertyreservationresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_property_resident

Updates the PropertyResident identified by `id`. Provide the unified PropertyResident fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updatePropertyResident" method="put" path="/property/{connection_id}/resident/{id}" example="property_resident" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdatePropertyResidentRequest.new(
  property_resident: Models::Shared::PropertyResident.new(
    balance_amount: 1150.0,
    created_at: DateTime.iso8601('2020-07-09T03:49:17.269Z'),
    currency: 'USD',
    emails: [
      Models::Shared::PropertyEmail.new(
        email: 'sallie.daniel@hotmail.com',
        type: Models::Shared::PropertyEmailType::HOME
      ),
    ],
    first_name: 'Sallie',
    id: '0a71995c-a1fb-495e-846a-d45383e06d35',
    last_name: 'Daniel',
    metadata: [],
    move_in_at: DateTime.iso8601('2022-12-15T17:17:10.101Z'),
    name: 'Sallie Daniel',
    notes: 'Ait canto arguo optio ventus adiuvo odio abeo.',
    status: Models::Shared::PropertyResidentStatus::OTHER,
    telephones: [
      Models::Shared::PropertyTelephone.new(
        telephone: '+13365370073',
        type: Models::Shared::PropertyTelephoneType::MOBILE
      ),
    ],
    type: Models::Shared::PropertyResidentType::CO_RESIDENT,
    updated_at: DateTime.iso8601('2022-01-02T08:07:55.235Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.property.update_property_resident(request: req)

unless res.property_resident.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                     | Type                                                                                                          | Required                                                                                                      | Description                                                                                                   |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                     | [Models::Operations::UpdatePropertyResidentRequest](../../models/operations/updatepropertyresidentrequest.md) | :heavy_check_mark:                                                                                            | The request object to use for the request.                                                                    |

### Response

**[T.nilable(Models::Operations::UpdatePropertyResidentResponse)](../../models/operations/updatepropertyresidentresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_property_review

Updates the PropertyReview identified by `id`. Provide the unified PropertyReview fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updatePropertyReview" method="put" path="/property/{connection_id}/review/{id}" example="property_review" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdatePropertyReviewRequest.new(
  property_review: Models::Shared::PropertyReview.new(
    author_name: 'Hilma Volkman',
    category_ratings: [
      Models::Shared::PropertyCategoryrating.new(
        category: Models::Shared::PropertyCategoryratingCategory::CLEANLINESS,
        comment: 'Sum blanditiis terreo adinventitias capitulus dolorem verus studio voluptates temperantia.',
        rating: 5.0
      ),
      Models::Shared::PropertyCategoryrating.new(
        category: Models::Shared::PropertyCategoryratingCategory::ACCURACY,
        comment: 'Avarus caelum curvo utor odit arcesso quisquam.',
        rating: 4.0
      ),
      Models::Shared::PropertyCategoryrating.new(
        category: Models::Shared::PropertyCategoryratingCategory::COMMUNICATION,
        rating: 1.0
      ),
      Models::Shared::PropertyCategoryrating.new(
        category: Models::Shared::PropertyCategoryratingCategory::CHECKIN,
        rating: 1.0
      ),
      Models::Shared::PropertyCategoryrating.new(
        category: Models::Shared::PropertyCategoryratingCategory::LOCATION,
        rating: 2.0
      ),
      Models::Shared::PropertyCategoryrating.new(
        category: Models::Shared::PropertyCategoryratingCategory::VALUE,
        comment: 'Iusto artificiose odit nemo sui.',
        rating: 5.0
      ),
    ],
    content: 'Attonbitus comitatus auditor. Tergo nostrum deleo vomica comprehendo tertius summopere. Apparatus incidunt tabula pauci confido colo fugiat umquam perferendis amitto.',
    created_at: DateTime.iso8601('2022-10-17T11:17:07.682Z'),
    id: 'c39c3201-5fdc-4d29-bfef-f5929d7ab9d8',
    is_public: true,
    metadata: [],
    private_feedback: 'Patria stella magni.',
    rating: 3.0,
    source: 'Airbnb',
    updated_at: DateTime.iso8601('2026-04-06T11:14:15.104Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.property.update_property_review(request: req)

unless res.property_review.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                 | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                 | [Models::Operations::UpdatePropertyReviewRequest](../../models/operations/updatepropertyreviewrequest.md) | :heavy_check_mark:                                                                                        | The request object to use for the request.                                                                |

### Response

**[T.nilable(Models::Operations::UpdatePropertyReviewResponse)](../../models/operations/updatepropertyreviewresponse.md)**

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
    id: '7cd27031-0132-4b03-9cbf-58fd7d4b8cf0',
    image_urls: [],
    is_available: false,
    market_rent_amount: 3829.0,
    metadata: [],
    name: '1946',
    square_feet: 598.0,
    status: Models::Shared::PropertyUnitStatus::UNAVAILABLE,
    updated_at: DateTime.iso8601('2026-04-29T11:39:27.225Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.property.update_property_unit(request: req)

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
    completed_at: DateTime.iso8601('2021-12-17T02:01:33.369Z'),
    cost_amount: 1363.0,
    created_at: DateTime.iso8601('2020-02-29T13:01:14.602Z'),
    currency: 'USD',
    description: 'Substantia confido accommodo verumtamen valetudo numquam.',
    due_at: DateTime.iso8601('2024-01-05T21:50:39.334Z'),
    id: '10bdc378-b215-44b7-917d-dffc5abf82ad',
    is_entry_permitted: false,
    metadata: [],
    name: 'Broken dishwasher',
    priority: Models::Shared::Priority::HIGH,
    scheduled_at: DateTime.iso8601('2024-01-02T03:43:37.840Z'),
    status: Models::Shared::PropertyWorkorderStatus::COMPLETED,
    updated_at: DateTime.iso8601('2020-11-29T15:37:04.378Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.property.update_property_workorder(request: req)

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