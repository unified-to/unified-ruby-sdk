# Resident

## Overview

### Available Operations

* [create_property_resident](#create_property_resident) - Create a resident
* [get_property_resident](#get_property_resident) - Retrieve a resident
* [list_property_residents](#list_property_residents) - List all residents
* [patch_property_resident](#patch_property_resident) - Update a resident
* [remove_property_resident](#remove_property_resident) - Remove a resident
* [update_property_resident](#update_property_resident) - Update a resident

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
res = s.resident.create_property_resident(property_resident: Models::Shared::PropertyResident.new(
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
res = s.resident.get_property_resident(connection_id: '<id>', id: '<id>')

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
res = s.resident.list_property_residents(request: req)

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
res = s.resident.patch_property_resident(request: req)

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
res = s.resident.remove_property_resident(connection_id: '<id>', id: '<id>')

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
res = s.resident.update_property_resident(request: req)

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