# Partsale

## Overview

### Available Operations

* [create_dms_partsale](#create_dms_partsale) - Create a partsale
* [get_dms_partsale](#get_dms_partsale) - Retrieve a partsale
* [list_dms_partsales](#list_dms_partsales) - List all partsales
* [patch_dms_partsale](#patch_dms_partsale) - Update a partsale
* [update_dms_partsale](#update_dms_partsale) - Update a partsale

## create_dms_partsale

Creates a DmsPartsale. Provide the unified DmsPartsale fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created DmsPartsale.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createDmsPartsale" method="post" path="/dms/{connection_id}/partsale" example="dms_partsale" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.partsale.create_dms_partsale(dms_partsale: Models::Shared::DmsPartsale.new(
  cost_amount: 0.0,
  created_at: DateTime.iso8601('2023-05-22T03:39:30.335Z'),
  currency: 'USD',
  discount_amount: 0.0,
  freight_amount: 0.0,
  id: 'ee10621e-b826-4f75-b96e-bff3c4d156b2',
  lines: [
    Models::Shared::DmsPartline.new(
      id: '821762f8-13d9-40f4-9239-95846e9d662b',
      pay_type: Models::Shared::DmsPartlinePayType::CUSTOMER,
      quantity: 5.0,
      quantity_ordered: 5.0,
      total_amount: 491.45,
      unit_price_amount: 98.29
    ),
    Models::Shared::DmsPartline.new(
      id: '3a68f80f-3b67-431a-98ed-ff4872195ff1',
      pay_type: Models::Shared::DmsPartlinePayType::CUSTOMER,
      quantity: 2.0,
      quantity_ordered: 2.0,
      total_amount: 240.9,
      unit_price_amount: 120.45
    ),
    Models::Shared::DmsPartline.new(
      id: '5ac73cd4-9581-4e64-9f85-02bfe60244ee',
      pay_type: Models::Shared::DmsPartlinePayType::CUSTOMER,
      quantity: 3.0,
      quantity_ordered: 3.0,
      total_amount: 249.54,
      unit_price_amount: 83.18
    ),
  ],
  metadata: [],
  number: 'P292867',
  pay_type: Models::Shared::DmsPartsalePayType::CUSTOMER,
  status: Models::Shared::DmsPartsaleStatus::VOIDED,
  subtotal_amount: 981.89,
  tax_amount: 68.73,
  total_amount: 1050.62,
  type: Models::Shared::DmsPartsaleType::SALE,
  updated_at: DateTime.iso8601('2026-05-12T10:03:45.709Z')
), connection_id: '<id>')

unless res.dms_partsale.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `dms_partsale`                                                                                                                                   | [Models::Shared::DmsPartsale](../../models/shared/dmspartsale.md)                                                                                | :heavy_check_mark:                                                                                                                               | A parts counter sale, quote or return                                                                                                            |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreateDmsPartsaleQueryParamFields](../../models/operations/createdmspartsalequeryparamfields.md)>                  | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreateDmsPartsaleResponse)](../../models/operations/createdmspartsaleresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_dms_partsale

Retrieves a single DmsPartsale by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getDmsPartsale" method="get" path="/dms/{connection_id}/partsale/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.partsale.get_dms_partsale(connection_id: '<id>', id: '<id>')

unless res.dms_partsale.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Partsale                                                                                                                               |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetDmsPartsaleQueryParamFields](../../models/operations/getdmspartsalequeryparamfields.md)>                        | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetDmsPartsaleResponse)](../../models/operations/getdmspartsaleresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_dms_partsales

Returns a list of DmsPartsales. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listDmsPartsales" method="get" path="/dms/{connection_id}/partsale" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListDmsPartsalesRequest.new(
  connection_id: '<id>'
)
res = s.partsale.list_dms_partsales(request: req)

unless res.dms_partsales.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [Models::Operations::ListDmsPartsalesRequest](../../models/operations/listdmspartsalesrequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[T.nilable(Models::Operations::ListDmsPartsalesResponse)](../../models/operations/listdmspartsalesresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_dms_partsale

Updates the DmsPartsale identified by `id`. Provide the unified DmsPartsale fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchDmsPartsale" method="patch" path="/dms/{connection_id}/partsale/{id}" example="dms_partsale" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchDmsPartsaleRequest.new(
  dms_partsale: Models::Shared::DmsPartsale.new(
    cost_amount: 0.0,
    created_at: DateTime.iso8601('2023-05-22T03:39:30.335Z'),
    currency: 'USD',
    discount_amount: 0.0,
    freight_amount: 0.0,
    id: '9dcbe217-e7e0-4aa2-aef7-5b39736717ef',
    lines: [
      Models::Shared::DmsPartline.new(
        id: '43b35b0d-9beb-41c7-ad7d-b911e713ee5f',
        pay_type: Models::Shared::DmsPartlinePayType::CUSTOMER,
        quantity: 5.0,
        quantity_ordered: 5.0,
        total_amount: 491.45,
        unit_price_amount: 98.29
      ),
      Models::Shared::DmsPartline.new(
        id: 'a79bb98c-63ba-40e8-b8dd-108bb303c37f',
        pay_type: Models::Shared::DmsPartlinePayType::CUSTOMER,
        quantity: 2.0,
        quantity_ordered: 2.0,
        total_amount: 240.9,
        unit_price_amount: 120.45
      ),
      Models::Shared::DmsPartline.new(
        id: '8480f7dc-b554-41a7-b4dd-634bd58e815e',
        pay_type: Models::Shared::DmsPartlinePayType::CUSTOMER,
        quantity: 3.0,
        quantity_ordered: 3.0,
        total_amount: 249.54,
        unit_price_amount: 83.18
      ),
    ],
    metadata: [],
    number: 'P292867',
    pay_type: Models::Shared::DmsPartsalePayType::CUSTOMER,
    status: Models::Shared::DmsPartsaleStatus::VOIDED,
    subtotal_amount: 981.89,
    tax_amount: 68.73,
    total_amount: 1050.62,
    type: Models::Shared::DmsPartsaleType::SALE,
    updated_at: DateTime.iso8601('2026-05-12T10:03:45.724Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.partsale.patch_dms_partsale(request: req)

unless res.dms_partsale.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [Models::Operations::PatchDmsPartsaleRequest](../../models/operations/patchdmspartsalerequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[T.nilable(Models::Operations::PatchDmsPartsaleResponse)](../../models/operations/patchdmspartsaleresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_dms_partsale

Updates the DmsPartsale identified by `id`. Provide the unified DmsPartsale fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateDmsPartsale" method="put" path="/dms/{connection_id}/partsale/{id}" example="dms_partsale" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdateDmsPartsaleRequest.new(
  dms_partsale: Models::Shared::DmsPartsale.new(
    cost_amount: 0.0,
    created_at: DateTime.iso8601('2023-05-22T03:39:30.335Z'),
    currency: 'USD',
    discount_amount: 0.0,
    freight_amount: 0.0,
    id: '9dcbe217-e7e0-4aa2-aef7-5b39736717ef',
    lines: [
      Models::Shared::DmsPartline.new(
        id: '43b35b0d-9beb-41c7-ad7d-b911e713ee5f',
        pay_type: Models::Shared::DmsPartlinePayType::CUSTOMER,
        quantity: 5.0,
        quantity_ordered: 5.0,
        total_amount: 491.45,
        unit_price_amount: 98.29
      ),
      Models::Shared::DmsPartline.new(
        id: 'a79bb98c-63ba-40e8-b8dd-108bb303c37f',
        pay_type: Models::Shared::DmsPartlinePayType::CUSTOMER,
        quantity: 2.0,
        quantity_ordered: 2.0,
        total_amount: 240.9,
        unit_price_amount: 120.45
      ),
      Models::Shared::DmsPartline.new(
        id: '8480f7dc-b554-41a7-b4dd-634bd58e815e',
        pay_type: Models::Shared::DmsPartlinePayType::CUSTOMER,
        quantity: 3.0,
        quantity_ordered: 3.0,
        total_amount: 249.54,
        unit_price_amount: 83.18
      ),
    ],
    metadata: [],
    number: 'P292867',
    pay_type: Models::Shared::DmsPartsalePayType::CUSTOMER,
    status: Models::Shared::DmsPartsaleStatus::VOIDED,
    subtotal_amount: 981.89,
    tax_amount: 68.73,
    total_amount: 1050.62,
    type: Models::Shared::DmsPartsaleType::SALE,
    updated_at: DateTime.iso8601('2026-05-12T10:03:45.724Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.partsale.update_dms_partsale(request: req)

unless res.dms_partsale.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                           | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `request`                                                                                           | [Models::Operations::UpdateDmsPartsaleRequest](../../models/operations/updatedmspartsalerequest.md) | :heavy_check_mark:                                                                                  | The request object to use for the request.                                                          |

### Response

**[T.nilable(Models::Operations::UpdateDmsPartsaleResponse)](../../models/operations/updatedmspartsaleresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |