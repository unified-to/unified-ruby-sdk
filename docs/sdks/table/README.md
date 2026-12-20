# Table

## Overview

### Available Operations

* [create_datastore_table](#create_datastore_table) - Create a table
* [get_commerce_table](#get_commerce_table) - Retrieve a table
* [get_datastore_table](#get_datastore_table) - Retrieve a table
* [list_commerce_tables](#list_commerce_tables) - List all tables
* [list_datastore_tables](#list_datastore_tables) - List all tables
* [patch_datastore_table](#patch_datastore_table) - Update a table
* [remove_datastore_table](#remove_datastore_table) - Remove a table
* [update_datastore_table](#update_datastore_table) - Update a table

## create_datastore_table

Creates a DatastoreTable. Provide the unified DatastoreTable fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created DatastoreTable.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createDatastoreTable" method="post" path="/datastore/{connection_id}/table" example="datastore_table" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.table.create_datastore_table(datastore_table: Models::Shared::DatastoreTable.new(
  created_at: DateTime.iso8601('2022-05-22T04:49:00.762Z'),
  description: 'Carpo vomito magni tantum tubineus corona deputo.',
  fields_: [
    Models::Shared::DatastoreField.new(
      description: 'Basium accendo conservo curto thesis amet supellex.',
      id: 'a71224d9-c6bd-4108-862c-ebce5df2e39a',
      is_indexed: true,
      is_unique: true,
      name: 'Cassin - Greenfelder',
      original_type: 'tenus',
      scale: 64.0,
      type: Models::Shared::DatastoreFieldType::SINGLE_SELECT
    ),
    Models::Shared::DatastoreField.new(
      description: 'Alo admiratio vallum decet tamquam utilis callide adhuc verumtamen.',
      id: 'f6c62773-0a10-4aa5-9f4a-00ea1d8459fc',
      is_nullable: true,
      is_unique: true,
      name: 'Gerhold, Hermiston and Schmidt',
      original_type: 'doloremque',
      precision: 57.0,
      type: Models::Shared::DatastoreFieldType::SINGLE_SELECT
    ),
    Models::Shared::DatastoreField.new(
      description: 'Celer charisma coniuratio usus audax articulus triumphus tametsi cura.',
      id: '78d4540f-deb5-4e10-b298-74372e03f8d5',
      is_indexed: true,
      is_nullable: true,
      is_unique: true,
      max_length: 62.0,
      name: 'McDermott LLC',
      original_type: 'tenetur',
      precision: 47.0,
      type: Models::Shared::DatastoreFieldType::NUMBER
    ),
    Models::Shared::DatastoreField.new(
      description: 'Adficio voluptatibus ciminatio.',
      id: '71af621d-b690-4235-8163-e07d73b0f55c',
      name: 'Koch - Krajcik',
      original_type: 'umbra',
      precision: 94.0,
      scale: 24.0,
      type: Models::Shared::DatastoreFieldType::RELATION
    ),
    Models::Shared::DatastoreField.new(
      description: 'Demitto ullam solium bellicus urbs concedo.',
      id: '03b15582-3f31-4fb2-b03f-b666fed28044',
      is_indexed: true,
      is_primary_key: true,
      is_required: true,
      name: 'Kling - Bosco',
      original_type: 'venustas',
      scale: 68.0,
      type: Models::Shared::DatastoreFieldType::EMAIL
    ),
  ],
  id: '657e2d8b-802c-49cd-86ca-a555ccc67c68',
  metadata: [],
  name: 'Bauch LLC',
  relationships: [
    Models::Shared::DatastoreRelationship.new(
      field: 'Nikolaus - Kub',
      name: 'Brakus and Sons',
      table_id: '657e2d8b-802c-49cd-86ca-a555ccc67c68',
      type: Models::Shared::DatastoreRelationshipType::MANY
    ),
  ],
  updated_at: DateTime.iso8601('2022-08-15T21:09:26.137Z'),
  web_url: 'https://torn-bench.biz/'
), connection_id: '<id>')

unless res.datastore_table.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `datastore_table`                                                                                                                                | [Models::Shared::DatastoreTable](../../models/shared/datastoretable.md)                                                                          | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreateDatastoreTableQueryParamFields](../../models/operations/createdatastoretablequeryparamfields.md)>            | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreateDatastoreTableResponse)](../../models/operations/createdatastoretableresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_commerce_table

Retrieves a single CommerceTable by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getCommerceTable" method="get" path="/commerce/{connection_id}/table/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.table.get_commerce_table(connection_id: '<id>', id: '<id>')

unless res.commerce_table.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Table                                                                                                                                  |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetCommerceTableQueryParamFields](../../models/operations/getcommercetablequeryparamfields.md)>                    | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetCommerceTableResponse)](../../models/operations/getcommercetableresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_datastore_table

Retrieves a single DatastoreTable by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getDatastoreTable" method="get" path="/datastore/{connection_id}/table/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.table.get_datastore_table(connection_id: '<id>', id: '<id>')

unless res.datastore_table.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Table                                                                                                                                  |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetDatastoreTableQueryParamFields](../../models/operations/getdatastoretablequeryparamfields.md)>                  | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetDatastoreTableResponse)](../../models/operations/getdatastoretableresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_commerce_tables

Returns a list of CommerceTables. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listCommerceTables" method="get" path="/commerce/{connection_id}/table" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListCommerceTablesRequest.new(
  connection_id: '<id>'
)
res = s.table.list_commerce_tables(request: req)

unless res.commerce_tables.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                             | Type                                                                                                  | Required                                                                                              | Description                                                                                           |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `request`                                                                                             | [Models::Operations::ListCommerceTablesRequest](../../models/operations/listcommercetablesrequest.md) | :heavy_check_mark:                                                                                    | The request object to use for the request.                                                            |

### Response

**[T.nilable(Models::Operations::ListCommerceTablesResponse)](../../models/operations/listcommercetablesresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_datastore_tables

Returns a list of DatastoreTables. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listDatastoreTables" method="get" path="/datastore/{connection_id}/table" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListDatastoreTablesRequest.new(
  connection_id: '<id>'
)
res = s.table.list_datastore_tables(request: req)

unless res.datastore_tables.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                               | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `request`                                                                                               | [Models::Operations::ListDatastoreTablesRequest](../../models/operations/listdatastoretablesrequest.md) | :heavy_check_mark:                                                                                      | The request object to use for the request.                                                              |

### Response

**[T.nilable(Models::Operations::ListDatastoreTablesResponse)](../../models/operations/listdatastoretablesresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_datastore_table

Updates the DatastoreTable identified by `id`. Provide the unified DatastoreTable fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchDatastoreTable" method="patch" path="/datastore/{connection_id}/table/{id}" example="datastore_table" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchDatastoreTableRequest.new(
  datastore_table: Models::Shared::DatastoreTable.new(
    created_at: DateTime.iso8601('2022-05-22T04:49:00.762Z'),
    description: 'Carpo vomito magni tantum tubineus corona deputo.',
    fields_: [
      Models::Shared::DatastoreField.new(
        description: 'Basium accendo conservo curto thesis amet supellex.',
        id: 'c357fa66-7d66-4b4a-ac0e-96992639dc6a',
        is_indexed: true,
        is_unique: true,
        name: 'Cassin - Greenfelder',
        original_type: 'tenus',
        scale: 64.0,
        type: Models::Shared::DatastoreFieldType::SINGLE_SELECT
      ),
      Models::Shared::DatastoreField.new(
        description: 'Alo admiratio vallum decet tamquam utilis callide adhuc verumtamen.',
        id: 'c01f2827-ea46-48db-bbdf-cab03371a72c',
        is_nullable: true,
        is_unique: true,
        name: 'Gerhold, Hermiston and Schmidt',
        original_type: 'doloremque',
        precision: 57.0,
        type: Models::Shared::DatastoreFieldType::SINGLE_SELECT
      ),
      Models::Shared::DatastoreField.new(
        description: 'Celer charisma coniuratio usus audax articulus triumphus tametsi cura.',
        id: 'dccd8bd0-0b3a-487f-a1f5-03ef2d4b5c20',
        is_indexed: true,
        is_nullable: true,
        is_unique: true,
        max_length: 62.0,
        name: 'McDermott LLC',
        original_type: 'tenetur',
        precision: 47.0,
        type: Models::Shared::DatastoreFieldType::NUMBER
      ),
      Models::Shared::DatastoreField.new(
        description: 'Adficio voluptatibus ciminatio.',
        id: '516c188f-d766-4811-ab45-ba2848e3bc07',
        name: 'Koch - Krajcik',
        original_type: 'umbra',
        precision: 94.0,
        scale: 24.0,
        type: Models::Shared::DatastoreFieldType::RELATION
      ),
      Models::Shared::DatastoreField.new(
        description: 'Demitto ullam solium bellicus urbs concedo.',
        id: '81fb0c97-422a-4697-8c03-a3556136eb5d',
        is_indexed: true,
        is_primary_key: true,
        is_required: true,
        name: 'Kling - Bosco',
        original_type: 'venustas',
        scale: 68.0,
        type: Models::Shared::DatastoreFieldType::EMAIL
      ),
    ],
    id: '9fb92a15-7bfb-4d57-9cb5-15ae5c7ad99d',
    metadata: [],
    name: 'Bauch LLC',
    relationships: [
      Models::Shared::DatastoreRelationship.new(
        field: 'Nikolaus - Kub',
        name: 'Brakus and Sons',
        table_id: '9fb92a15-7bfb-4d57-9cb5-15ae5c7ad99d',
        type: Models::Shared::DatastoreRelationshipType::MANY
      ),
    ],
    updated_at: DateTime.iso8601('2022-08-15T21:09:26.137Z'),
    web_url: 'https://torn-bench.biz/'
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.table.patch_datastore_table(request: req)

unless res.datastore_table.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                               | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `request`                                                                                               | [Models::Operations::PatchDatastoreTableRequest](../../models/operations/patchdatastoretablerequest.md) | :heavy_check_mark:                                                                                      | The request object to use for the request.                                                              |

### Response

**[T.nilable(Models::Operations::PatchDatastoreTableResponse)](../../models/operations/patchdatastoretableresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## remove_datastore_table

Deletes the DatastoreTable identified by `id`.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removeDatastoreTable" method="delete" path="/datastore/{connection_id}/table/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.table.remove_datastore_table(connection_id: '<id>', id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                                          | Required                                                                                                                                                                                                                                      | Description                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connection_id`                                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the connection                                                                                                                                                                                                                          |
| `id`                                                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the Table                                                                                                                                                                                                                               |
| `notify`                                                                                                                                                                                                                                      | *T.nilable(T::Boolean)*                                                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                            | Whether to notify the people or systems attached to this resource (e.g. a calendar event's attendees) about its deletion. Only applies where the integration supports it; ignored otherwise. When omitted, the integration's default applies. |

### Response

**[T.nilable(Models::Operations::RemoveDatastoreTableResponse)](../../models/operations/removedatastoretableresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_datastore_table

Updates the DatastoreTable identified by `id`. Provide the unified DatastoreTable fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateDatastoreTable" method="put" path="/datastore/{connection_id}/table/{id}" example="datastore_table" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdateDatastoreTableRequest.new(
  datastore_table: Models::Shared::DatastoreTable.new(
    created_at: DateTime.iso8601('2022-05-22T04:49:00.762Z'),
    description: 'Carpo vomito magni tantum tubineus corona deputo.',
    fields_: [
      Models::Shared::DatastoreField.new(
        description: 'Basium accendo conservo curto thesis amet supellex.',
        id: 'c357fa66-7d66-4b4a-ac0e-96992639dc6a',
        is_indexed: true,
        is_unique: true,
        name: 'Cassin - Greenfelder',
        original_type: 'tenus',
        scale: 64.0,
        type: Models::Shared::DatastoreFieldType::SINGLE_SELECT
      ),
      Models::Shared::DatastoreField.new(
        description: 'Alo admiratio vallum decet tamquam utilis callide adhuc verumtamen.',
        id: 'c01f2827-ea46-48db-bbdf-cab03371a72c',
        is_nullable: true,
        is_unique: true,
        name: 'Gerhold, Hermiston and Schmidt',
        original_type: 'doloremque',
        precision: 57.0,
        type: Models::Shared::DatastoreFieldType::SINGLE_SELECT
      ),
      Models::Shared::DatastoreField.new(
        description: 'Celer charisma coniuratio usus audax articulus triumphus tametsi cura.',
        id: 'dccd8bd0-0b3a-487f-a1f5-03ef2d4b5c20',
        is_indexed: true,
        is_nullable: true,
        is_unique: true,
        max_length: 62.0,
        name: 'McDermott LLC',
        original_type: 'tenetur',
        precision: 47.0,
        type: Models::Shared::DatastoreFieldType::NUMBER
      ),
      Models::Shared::DatastoreField.new(
        description: 'Adficio voluptatibus ciminatio.',
        id: '516c188f-d766-4811-ab45-ba2848e3bc07',
        name: 'Koch - Krajcik',
        original_type: 'umbra',
        precision: 94.0,
        scale: 24.0,
        type: Models::Shared::DatastoreFieldType::RELATION
      ),
      Models::Shared::DatastoreField.new(
        description: 'Demitto ullam solium bellicus urbs concedo.',
        id: '81fb0c97-422a-4697-8c03-a3556136eb5d',
        is_indexed: true,
        is_primary_key: true,
        is_required: true,
        name: 'Kling - Bosco',
        original_type: 'venustas',
        scale: 68.0,
        type: Models::Shared::DatastoreFieldType::EMAIL
      ),
    ],
    id: '9fb92a15-7bfb-4d57-9cb5-15ae5c7ad99d',
    metadata: [],
    name: 'Bauch LLC',
    relationships: [
      Models::Shared::DatastoreRelationship.new(
        field: 'Nikolaus - Kub',
        name: 'Brakus and Sons',
        table_id: '9fb92a15-7bfb-4d57-9cb5-15ae5c7ad99d',
        type: Models::Shared::DatastoreRelationshipType::MANY
      ),
    ],
    updated_at: DateTime.iso8601('2022-08-15T21:09:26.137Z'),
    web_url: 'https://torn-bench.biz/'
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.table.update_datastore_table(request: req)

unless res.datastore_table.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                 | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                 | [Models::Operations::UpdateDatastoreTableRequest](../../models/operations/updatedatastoretablerequest.md) | :heavy_check_mark:                                                                                        | The request object to use for the request.                                                                |

### Response

**[T.nilable(Models::Operations::UpdateDatastoreTableResponse)](../../models/operations/updatedatastoretableresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |