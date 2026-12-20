# Company

## Overview

### Available Operations

* [create_ats_company](#create_ats_company) - Create a company
* [create_crm_company](#create_crm_company) - Create a company
* [create_hris_company](#create_hris_company) - Create a company
* [get_ats_company](#get_ats_company) - Retrieve a company
* [get_crm_company](#get_crm_company) - Retrieve a company
* [get_hris_company](#get_hris_company) - Retrieve a company
* [list_ats_companies](#list_ats_companies) - List all companies
* [list_crm_companies](#list_crm_companies) - List all companies
* [list_enrich_companies](#list_enrich_companies) - Retrieve enrichment information for a company
* [list_hris_companies](#list_hris_companies) - List all companies
* [patch_ats_company](#patch_ats_company) - Update a company
* [patch_crm_company](#patch_crm_company) - Update a company
* [patch_hris_company](#patch_hris_company) - Update a company
* [remove_ats_company](#remove_ats_company) - Remove a company
* [remove_crm_company](#remove_crm_company) - Remove a company
* [remove_hris_company](#remove_hris_company) - Remove a company
* [search_enrich_companies](#search_enrich_companies) - Search for companies
* [update_ats_company](#update_ats_company) - Update a company
* [update_crm_company](#update_crm_company) - Update a company
* [update_hris_company](#update_hris_company) - Update a company

## create_ats_company

Creates a AtsCompany. Provide the unified AtsCompany fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AtsCompany.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createAtsCompany" method="post" path="/ats/{connection_id}/company" example="ats_company" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.company.create_ats_company(ats_company: Models::Shared::AtsCompany.new(
  created_at: DateTime.iso8601('2019-04-22T03:50:02.920Z'),
  fees: [
    Models::Shared::AtsFee.new(
      percentage: 23.0,
      type: Models::Shared::AtsFeeType::CONTINGENCY
    ),
  ],
  id: 'ed26c907-ef96-4da6-a459-ddb47e82babf',
  name: 'Streich, Mohr and Barton',
  phone: '245-586-5728 x0090',
  updated_at: DateTime.iso8601('2020-10-12T13:48:03.623Z'),
  website_url: 'https://www.streichmohr.com'
), connection_id: '<id>')

unless res.ats_company.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ats_company`                                                                                                                                    | [Models::Shared::AtsCompany](../../models/shared/atscompany.md)                                                                                  | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreateAtsCompanyQueryParamFields](../../models/operations/createatscompanyqueryparamfields.md)>                    | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreateAtsCompanyResponse)](../../models/operations/createatscompanyresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## create_crm_company

Creates a CrmCompany. Provide the unified CrmCompany fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created CrmCompany.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createCrmCompany" method="post" path="/crm/{connection_id}/company" example="crm_company" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.company.create_crm_company(crm_company: Models::Shared::CrmCompany.new(
  address: Models::Shared::PropertyCrmCompanyAddress.new(
    address1: '9269 Kian Terrace',
    address2: 'Suite 220',
    city: 'Horaceboro',
    country_code: 'US',
    postal_code: '89395-7968',
    region: 'Alabama',
    region_code: 'SD'
  ),
  created_at: DateTime.iso8601('2020-05-11T18:26:32.925Z'),
  description: 'Quis autem.',
  domains: [
    'muellergroup.com',
  ],
  emails: [
    Models::Shared::CrmEmail.new(
      email: 'info@muellergroup.com',
      type: Models::Shared::CrmEmailType::WORK
    ),
    Models::Shared::CrmEmail.new(
      email: 'sales@muellergroup.com',
      type: Models::Shared::CrmEmailType::WORK
    ),
    Models::Shared::CrmEmail.new(
      email: 'support@muellergroup.com',
      type: Models::Shared::CrmEmailType::WORK
    ),
  ],
  employees: 4177.0,
  id: '65e882d8-86d7-4c5b-9714-a4702e6425d0',
  industry: 'Accounts',
  is_active: true,
  link_urls: [
    'https://www.linkedin.com/company/mueller-group',
  ],
  logo_url: 'https://www.muellergroup.com/logo.png',
  metadata: [
    Models::Shared::CrmMetadata.new(
      extra_data: {
        'display_name' => 'Custom Property',
      },
      format: Models::Shared::CrmMetadataFormat::TEXT,
      id: 'e1bb5c52-29e6-4598-85d5-3885b2a33595',
      namespace: 'custom',
      slug: 'custom_property',
      value: 'crur'
    ),
  ],
  name: 'Mueller Group',
  tags: [
    'capitulus',
    'consequuntur',
    'spoliatio',
  ],
  telephones: [
    Models::Shared::CrmTelephone.new(
      telephone: '(858) 826-5232',
      type: Models::Shared::CrmTelephoneType::HOME
    ),
  ],
  timezone: 'Australia/Hobart',
  updated_at: DateTime.iso8601('2025-04-16T06:57:13.016Z'),
  websites: [
    'https://www.muellergroup.com',
  ]
), connection_id: '<id>')

unless res.crm_company.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `crm_company`                                                                                                                                    | [Models::Shared::CrmCompany](../../models/shared/crmcompany.md)                                                                                  | :heavy_check_mark:                                                                                                                               | A company represents an organization that optionally is associated with a deal and/or contacts                                                   |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreateCrmCompanyQueryParamFields](../../models/operations/createcrmcompanyqueryparamfields.md)>                    | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreateCrmCompanyResponse)](../../models/operations/createcrmcompanyresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## create_hris_company

Creates a HrisCompany. Provide the unified HrisCompany fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created HrisCompany.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createHrisCompany" method="post" path="/hris/{connection_id}/company" example="hris_company" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.company.create_hris_company(hris_company: Models::Shared::HrisCompany.new(
  address: Models::Shared::PropertyHrisCompanyAddress.new(
    address1: '5991 Emmett Avenue',
    city: 'Rosellafort',
    country_code: 'US',
    postal_code: '89875',
    region: 'Oklahoma',
    region_code: 'DE'
  ),
  created_at: DateTime.iso8601('2021-05-02T22:27:38.970Z'),
  id: 'b2042eb9-106c-4a1b-9635-8eb80fa2433e',
  legal_name: 'Robel LLC LLC',
  metadata: [],
  name: 'Robel LLC',
  updated_at: DateTime.iso8601('2026-12-06T10:46:42.743Z')
), connection_id: '<id>')

unless res.hris_company.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `hris_company`                                                                                                                                   | [Models::Shared::HrisCompany](../../models/shared/hriscompany.md)                                                                                | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreateHrisCompanyQueryParamFields](../../models/operations/createhriscompanyqueryparamfields.md)>                  | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreateHrisCompanyResponse)](../../models/operations/createhriscompanyresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_ats_company

Retrieves a single AtsCompany by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getAtsCompany" method="get" path="/ats/{connection_id}/company/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.company.get_ats_company(connection_id: '<id>', id: '<id>')

unless res.ats_company.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Company                                                                                                                                |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetAtsCompanyQueryParamFields](../../models/operations/getatscompanyqueryparamfields.md)>                          | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetAtsCompanyResponse)](../../models/operations/getatscompanyresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_crm_company

Retrieves a single CrmCompany by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getCrmCompany" method="get" path="/crm/{connection_id}/company/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.company.get_crm_company(connection_id: '<id>', id: '<id>')

unless res.crm_company.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Company                                                                                                                                |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetCrmCompanyQueryParamFields](../../models/operations/getcrmcompanyqueryparamfields.md)>                          | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetCrmCompanyResponse)](../../models/operations/getcrmcompanyresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_hris_company

Retrieves a single HrisCompany by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getHrisCompany" method="get" path="/hris/{connection_id}/company/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.company.get_hris_company(connection_id: '<id>', id: '<id>')

unless res.hris_company.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Company                                                                                                                                |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetHrisCompanyQueryParamFields](../../models/operations/gethriscompanyqueryparamfields.md)>                        | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetHrisCompanyResponse)](../../models/operations/gethriscompanyresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_ats_companies

Returns a list of AtsCompanies. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listAtsCompanies" method="get" path="/ats/{connection_id}/company" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListAtsCompaniesRequest.new(
  connection_id: '<id>'
)
res = s.company.list_ats_companies(request: req)

unless res.ats_companies.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [Models::Operations::ListAtsCompaniesRequest](../../models/operations/listatscompaniesrequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[T.nilable(Models::Operations::ListAtsCompaniesResponse)](../../models/operations/listatscompaniesresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_crm_companies

Returns a list of CrmCompanies. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listCrmCompanies" method="get" path="/crm/{connection_id}/company" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListCrmCompaniesRequest.new(
  connection_id: '<id>'
)
res = s.company.list_crm_companies(request: req)

unless res.crm_companies.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [Models::Operations::ListCrmCompaniesRequest](../../models/operations/listcrmcompaniesrequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[T.nilable(Models::Operations::ListCrmCompaniesResponse)](../../models/operations/listcrmcompaniesresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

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
res = s.company.list_enrich_companies(connection_id: '<id>')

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

## list_hris_companies

Returns a list of HrisCompanies. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listHrisCompanies" method="get" path="/hris/{connection_id}/company" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListHrisCompaniesRequest.new(
  connection_id: '<id>'
)
res = s.company.list_hris_companies(request: req)

unless res.hris_companies.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                           | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `request`                                                                                           | [Models::Operations::ListHrisCompaniesRequest](../../models/operations/listhriscompaniesrequest.md) | :heavy_check_mark:                                                                                  | The request object to use for the request.                                                          |

### Response

**[T.nilable(Models::Operations::ListHrisCompaniesResponse)](../../models/operations/listhriscompaniesresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_ats_company

Updates the AtsCompany identified by `id`. Provide the unified AtsCompany fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchAtsCompany" method="patch" path="/ats/{connection_id}/company/{id}" example="ats_company" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchAtsCompanyRequest.new(
  ats_company: Models::Shared::AtsCompany.new(
    created_at: DateTime.iso8601('2019-04-22T03:50:02.920Z'),
    fees: [
      Models::Shared::AtsFee.new(
        percentage: 23.0,
        type: Models::Shared::AtsFeeType::CONTINGENCY
      ),
    ],
    id: '97e327af-fe1d-4fb2-bffb-c2ab03d72b66',
    name: 'Streich, Mohr and Barton',
    phone: '245-586-5728 x0090',
    updated_at: DateTime.iso8601('2020-10-12T13:48:03.624Z'),
    website_url: 'https://www.streichmohr.com'
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.company.patch_ats_company(request: req)

unless res.ats_company.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `request`                                                                                       | [Models::Operations::PatchAtsCompanyRequest](../../models/operations/patchatscompanyrequest.md) | :heavy_check_mark:                                                                              | The request object to use for the request.                                                      |

### Response

**[T.nilable(Models::Operations::PatchAtsCompanyResponse)](../../models/operations/patchatscompanyresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_crm_company

Updates the CrmCompany identified by `id`. Provide the unified CrmCompany fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchCrmCompany" method="patch" path="/crm/{connection_id}/company/{id}" example="crm_company" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchCrmCompanyRequest.new(
  crm_company: Models::Shared::CrmCompany.new(
    address: Models::Shared::PropertyCrmCompanyAddress.new(
      address1: '9269 Kian Terrace',
      address2: 'Suite 220',
      city: 'Horaceboro',
      country_code: 'US',
      postal_code: '89395-7968',
      region: 'Alabama',
      region_code: 'SD'
    ),
    created_at: DateTime.iso8601('2020-05-11T18:26:32.925Z'),
    description: 'Quis autem.',
    domains: [
      'muellergroup.com',
    ],
    emails: [
      Models::Shared::CrmEmail.new(
        email: 'info@muellergroup.com',
        type: Models::Shared::CrmEmailType::WORK
      ),
      Models::Shared::CrmEmail.new(
        email: 'sales@muellergroup.com',
        type: Models::Shared::CrmEmailType::WORK
      ),
      Models::Shared::CrmEmail.new(
        email: 'support@muellergroup.com',
        type: Models::Shared::CrmEmailType::WORK
      ),
    ],
    employees: 4177.0,
    id: 'b57c8efe-2827-4a27-b6a7-3695b5250e1e',
    industry: 'Accounts',
    is_active: true,
    link_urls: [
      'https://www.linkedin.com/company/mueller-group',
    ],
    logo_url: 'https://www.muellergroup.com/logo.png',
    metadata: [
      Models::Shared::CrmMetadata.new(
        extra_data: {
          'display_name' => 'Custom Property',
        },
        format: Models::Shared::CrmMetadataFormat::TEXT,
        id: '8aa561e8-1887-4fac-a859-d8c3a01fe4d6',
        namespace: 'custom',
        slug: 'custom_property',
        value: 'crur'
      ),
    ],
    name: 'Mueller Group',
    tags: [
      'capitulus',
      'consequuntur',
      'spoliatio',
    ],
    telephones: [
      Models::Shared::CrmTelephone.new(
        telephone: '(858) 826-5232',
        type: Models::Shared::CrmTelephoneType::HOME
      ),
    ],
    timezone: 'Australia/Hobart',
    updated_at: DateTime.iso8601('2025-04-16T06:57:13.022Z'),
    websites: [
      'https://www.muellergroup.com',
    ]
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.company.patch_crm_company(request: req)

unless res.crm_company.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `request`                                                                                       | [Models::Operations::PatchCrmCompanyRequest](../../models/operations/patchcrmcompanyrequest.md) | :heavy_check_mark:                                                                              | The request object to use for the request.                                                      |

### Response

**[T.nilable(Models::Operations::PatchCrmCompanyResponse)](../../models/operations/patchcrmcompanyresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_hris_company

Updates the HrisCompany identified by `id`. Provide the unified HrisCompany fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchHrisCompany" method="patch" path="/hris/{connection_id}/company/{id}" example="hris_company" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchHrisCompanyRequest.new(
  hris_company: Models::Shared::HrisCompany.new(
    address: Models::Shared::PropertyHrisCompanyAddress.new(
      address1: '5991 Emmett Avenue',
      city: 'Rosellafort',
      country_code: 'US',
      postal_code: '89875',
      region: 'Oklahoma',
      region_code: 'DE'
    ),
    created_at: DateTime.iso8601('2021-05-02T22:27:38.970Z'),
    id: '7c0e6409-b0e4-4221-b82b-d68a1cf64be5',
    legal_name: 'Robel LLC LLC',
    metadata: [],
    name: 'Robel LLC',
    updated_at: DateTime.iso8601('2026-12-06T10:46:42.749Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.company.patch_hris_company(request: req)

unless res.hris_company.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [Models::Operations::PatchHrisCompanyRequest](../../models/operations/patchhriscompanyrequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[T.nilable(Models::Operations::PatchHrisCompanyResponse)](../../models/operations/patchhriscompanyresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## remove_ats_company

Deletes the AtsCompany identified by `id`.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removeAtsCompany" method="delete" path="/ats/{connection_id}/company/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.company.remove_ats_company(connection_id: '<id>', id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                                          | Required                                                                                                                                                                                                                                      | Description                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connection_id`                                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the connection                                                                                                                                                                                                                          |
| `id`                                                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the Company                                                                                                                                                                                                                             |
| `notify`                                                                                                                                                                                                                                      | *T.nilable(T::Boolean)*                                                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                            | Whether to notify the people or systems attached to this resource (e.g. a calendar event's attendees) about its deletion. Only applies where the integration supports it; ignored otherwise. When omitted, the integration's default applies. |

### Response

**[T.nilable(Models::Operations::RemoveAtsCompanyResponse)](../../models/operations/removeatscompanyresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## remove_crm_company

Deletes the CrmCompany identified by `id`.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removeCrmCompany" method="delete" path="/crm/{connection_id}/company/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.company.remove_crm_company(connection_id: '<id>', id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                                          | Required                                                                                                                                                                                                                                      | Description                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connection_id`                                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the connection                                                                                                                                                                                                                          |
| `id`                                                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the Company                                                                                                                                                                                                                             |
| `notify`                                                                                                                                                                                                                                      | *T.nilable(T::Boolean)*                                                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                            | Whether to notify the people or systems attached to this resource (e.g. a calendar event's attendees) about its deletion. Only applies where the integration supports it; ignored otherwise. When omitted, the integration's default applies. |

### Response

**[T.nilable(Models::Operations::RemoveCrmCompanyResponse)](../../models/operations/removecrmcompanyresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## remove_hris_company

Deletes the HrisCompany identified by `id`.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removeHrisCompany" method="delete" path="/hris/{connection_id}/company/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.company.remove_hris_company(connection_id: '<id>', id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                                          | Required                                                                                                                                                                                                                                      | Description                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connection_id`                                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the connection                                                                                                                                                                                                                          |
| `id`                                                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the Company                                                                                                                                                                                                                             |
| `notify`                                                                                                                                                                                                                                      | *T.nilable(T::Boolean)*                                                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                            | Whether to notify the people or systems attached to this resource (e.g. a calendar event's attendees) about its deletion. Only applies where the integration supports it; ignored otherwise. When omitted, the integration's default applies. |

### Response

**[T.nilable(Models::Operations::RemoveHrisCompanyResponse)](../../models/operations/removehriscompanyresponse.md)**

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
res = s.company.search_enrich_companies(request: req)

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

## update_ats_company

Updates the AtsCompany identified by `id`. Provide the unified AtsCompany fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateAtsCompany" method="put" path="/ats/{connection_id}/company/{id}" example="ats_company" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdateAtsCompanyRequest.new(
  ats_company: Models::Shared::AtsCompany.new(
    created_at: DateTime.iso8601('2019-04-22T03:50:02.920Z'),
    fees: [
      Models::Shared::AtsFee.new(
        percentage: 23.0,
        type: Models::Shared::AtsFeeType::CONTINGENCY
      ),
    ],
    id: '97e327af-fe1d-4fb2-bffb-c2ab03d72b66',
    name: 'Streich, Mohr and Barton',
    phone: '245-586-5728 x0090',
    updated_at: DateTime.iso8601('2020-10-12T13:48:03.624Z'),
    website_url: 'https://www.streichmohr.com'
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.company.update_ats_company(request: req)

unless res.ats_company.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [Models::Operations::UpdateAtsCompanyRequest](../../models/operations/updateatscompanyrequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[T.nilable(Models::Operations::UpdateAtsCompanyResponse)](../../models/operations/updateatscompanyresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_crm_company

Updates the CrmCompany identified by `id`. Provide the unified CrmCompany fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateCrmCompany" method="put" path="/crm/{connection_id}/company/{id}" example="crm_company" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdateCrmCompanyRequest.new(
  crm_company: Models::Shared::CrmCompany.new(
    address: Models::Shared::PropertyCrmCompanyAddress.new(
      address1: '9269 Kian Terrace',
      address2: 'Suite 220',
      city: 'Horaceboro',
      country_code: 'US',
      postal_code: '89395-7968',
      region: 'Alabama',
      region_code: 'SD'
    ),
    created_at: DateTime.iso8601('2020-05-11T18:26:32.925Z'),
    description: 'Quis autem.',
    domains: [
      'muellergroup.com',
    ],
    emails: [
      Models::Shared::CrmEmail.new(
        email: 'info@muellergroup.com',
        type: Models::Shared::CrmEmailType::WORK
      ),
      Models::Shared::CrmEmail.new(
        email: 'sales@muellergroup.com',
        type: Models::Shared::CrmEmailType::WORK
      ),
      Models::Shared::CrmEmail.new(
        email: 'support@muellergroup.com',
        type: Models::Shared::CrmEmailType::WORK
      ),
    ],
    employees: 4177.0,
    id: 'b57c8efe-2827-4a27-b6a7-3695b5250e1e',
    industry: 'Accounts',
    is_active: true,
    link_urls: [
      'https://www.linkedin.com/company/mueller-group',
    ],
    logo_url: 'https://www.muellergroup.com/logo.png',
    metadata: [
      Models::Shared::CrmMetadata.new(
        extra_data: {
          'display_name' => 'Custom Property',
        },
        format: Models::Shared::CrmMetadataFormat::TEXT,
        id: '8aa561e8-1887-4fac-a859-d8c3a01fe4d6',
        namespace: 'custom',
        slug: 'custom_property',
        value: 'crur'
      ),
    ],
    name: 'Mueller Group',
    tags: [
      'capitulus',
      'consequuntur',
      'spoliatio',
    ],
    telephones: [
      Models::Shared::CrmTelephone.new(
        telephone: '(858) 826-5232',
        type: Models::Shared::CrmTelephoneType::HOME
      ),
    ],
    timezone: 'Australia/Hobart',
    updated_at: DateTime.iso8601('2025-04-16T06:57:13.022Z'),
    websites: [
      'https://www.muellergroup.com',
    ]
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.company.update_crm_company(request: req)

unless res.crm_company.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [Models::Operations::UpdateCrmCompanyRequest](../../models/operations/updatecrmcompanyrequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[T.nilable(Models::Operations::UpdateCrmCompanyResponse)](../../models/operations/updatecrmcompanyresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_hris_company

Updates the HrisCompany identified by `id`. Provide the unified HrisCompany fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateHrisCompany" method="put" path="/hris/{connection_id}/company/{id}" example="hris_company" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdateHrisCompanyRequest.new(
  hris_company: Models::Shared::HrisCompany.new(
    address: Models::Shared::PropertyHrisCompanyAddress.new(
      address1: '5991 Emmett Avenue',
      city: 'Rosellafort',
      country_code: 'US',
      postal_code: '89875',
      region: 'Oklahoma',
      region_code: 'DE'
    ),
    created_at: DateTime.iso8601('2021-05-02T22:27:38.970Z'),
    id: '7c0e6409-b0e4-4221-b82b-d68a1cf64be5',
    legal_name: 'Robel LLC LLC',
    metadata: [],
    name: 'Robel LLC',
    updated_at: DateTime.iso8601('2026-12-06T10:46:42.749Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.company.update_hris_company(request: req)

unless res.hris_company.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                           | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `request`                                                                                           | [Models::Operations::UpdateHrisCompanyRequest](../../models/operations/updatehriscompanyrequest.md) | :heavy_check_mark:                                                                                  | The request object to use for the request.                                                          |

### Response

**[T.nilable(Models::Operations::UpdateHrisCompanyResponse)](../../models/operations/updatehriscompanyresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |