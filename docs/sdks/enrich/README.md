# Enrich

## Overview

### Available Operations

* [list_enrich_companies](#list_enrich_companies) - Retrieve enrichment information for a company
* [list_enrich_locations](#list_enrich_locations) - Retrieve geocoding information for a location
* [list_enrich_people](#list_enrich_people) - Retrieve enrichment information for a person
* [search_enrich_companies](#search_enrich_companies) - Search for companies
* [search_enrich_people](#search_enrich_people) - Search for people

## list_enrich_companies

Retrieve enrichment information for a company

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listEnrichCompanies" method="get" path="/enrich/{connection_id}/company" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.enrich.list_enrich_companies(connection_id: '<id>')

unless res.enrich_company.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                         | Type                                                                                                              | Required                                                                                                          | Description                                                                                                       |
| ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `connection_id`                                                                                                   | *::String*                                                                                                        | :heavy_check_mark:                                                                                                | ID of the connection                                                                                              |
| `country`                                                                                                         | *T.nilable(::String)*                                                                                             | :heavy_minus_sign:                                                                                                | The company's country (an ISO 3166-1 alpha-2 code or a name), to narrow the lookup; required by some integrations |
| `domain`                                                                                                          | *T.nilable(::String)*                                                                                             | :heavy_minus_sign:                                                                                                | The domain of the company to search                                                                               |
| `name`                                                                                                            | *T.nilable(::String)*                                                                                             | :heavy_minus_sign:                                                                                                | The name of the company to search                                                                                 |

### Response

**[T.nilable(Models::Operations::ListEnrichCompaniesResponse)](../../models/operations/listenrichcompaniesresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_enrich_locations

Forward geocoding: give an address as one line of text, or its parts. Reverse geocoding: give a latitude and longitude. Returns the best match.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listEnrichLocations" method="get" path="/enrich/{connection_id}/location" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListEnrichLocationsRequest.new(
  connection_id: '<id>'
)
res = s.enrich.list_enrich_locations(request: req)

unless res.enrich_location.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                               | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `request`                                                                                               | [Models::Operations::ListEnrichLocationsRequest](../../models/operations/listenrichlocationsrequest.md) | :heavy_check_mark:                                                                                      | The request object to use for the request.                                                              |

### Response

**[T.nilable(Models::Operations::ListEnrichLocationsResponse)](../../models/operations/listenrichlocationsresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_enrich_people

Retrieve enrichment information for a person

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listEnrichPeople" method="get" path="/enrich/{connection_id}/person" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListEnrichPeopleRequest.new(
  connection_id: '<id>'
)
res = s.enrich.list_enrich_people(request: req)

unless res.enrich_person.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [Models::Operations::ListEnrichPeopleRequest](../../models/operations/listenrichpeoplerequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[T.nilable(Models::Operations::ListEnrichPeopleResponse)](../../models/operations/listenrichpeopleresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## search_enrich_companies

Returns the companies matching the search parameters. Search results may hold fewer fields than a lookup; enrich a result by its domain for the rest.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="searchEnrichCompanies" method="get" path="/enrich/{connection_id}/company/search" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::SearchEnrichCompaniesRequest.new(
  connection_id: '<id>'
)
res = s.enrich.search_enrich_companies(request: req)

unless res.enrich_companies.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                   | [Models::Operations::SearchEnrichCompaniesRequest](../../models/operations/searchenrichcompaniesrequest.md) | :heavy_check_mark:                                                                                          | The request object to use for the request.                                                                  |

### Response

**[T.nilable(Models::Operations::SearchEnrichCompaniesResponse)](../../models/operations/searchenrichcompaniesresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## search_enrich_people

Returns the people matching the search parameters. Search results may hold fewer fields than a lookup; enrich a result by its id for the rest.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="searchEnrichPeople" method="get" path="/enrich/{connection_id}/person/search" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::SearchEnrichPeopleRequest.new(
  connection_id: '<id>'
)
res = s.enrich.search_enrich_people(request: req)

unless res.enrich_persons.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                             | Type                                                                                                  | Required                                                                                              | Description                                                                                           |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `request`                                                                                             | [Models::Operations::SearchEnrichPeopleRequest](../../models/operations/searchenrichpeoplerequest.md) | :heavy_check_mark:                                                                                    | The request object to use for the request.                                                            |

### Response

**[T.nilable(Models::Operations::SearchEnrichPeopleResponse)](../../models/operations/searchenrichpeopleresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |