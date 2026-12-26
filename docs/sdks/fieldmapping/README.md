# Fieldmapping

## Overview

### Available Operations

* [create_unified_fieldmapping](#create_unified_fieldmapping) - Create field mappings for an integration and object
* [get_unified_fieldmapping](#get_unified_fieldmapping) - Retrieve field mappings
* [list_unified_fieldmappings](#list_unified_fieldmappings) - List field mappings
* [patch_unified_fieldmapping](#patch_unified_fieldmapping) - Update field mappings
* [remove_unified_fieldmapping](#remove_unified_fieldmapping) - Remove field mappings
* [update_unified_fieldmapping](#update_unified_fieldmapping) - Update field mappings

## create_unified_fieldmapping

Create field mappings for an integration and object

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createUnifiedFieldmapping" method="post" path="/unified/fieldmapping" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Shared::Fieldmapping.new(
  integration_type: '<value>',
  mappings: [
    Models::Shared::FieldmappingMapping.new(
      name: '<value>',
      source: '<value>'
    ),
  ],
  object_type: Models::Shared::FieldmappingObjectType::HRIS_EMPLOYEE
)
res = s.fieldmapping.create_unified_fieldmapping(request: req)

unless res.fieldmapping.nil?
  # handle response
end

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `request`                                                           | [Models::Shared::Fieldmapping](../../models/shared/fieldmapping.md) | :heavy_check_mark:                                                  | The request object to use for the request.                          |

### Response

**[T.nilable(Models::Operations::CreateUnifiedFieldmappingResponse)](../../models/operations/createunifiedfieldmappingresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_unified_fieldmapping

Retrieve field mappings

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getUnifiedFieldmapping" method="get" path="/unified/fieldmapping/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.fieldmapping.get_unified_fieldmapping(id: '<id>')

unless res.fieldmapping.nil?
  # handle response
end

```

### Parameters

| Parameter              | Type                   | Required               | Description            |
| ---------------------- | ---------------------- | ---------------------- | ---------------------- |
| `id`                   | *::String*             | :heavy_check_mark:     | ID of the Fieldmapping |

### Response

**[T.nilable(Models::Operations::GetUnifiedFieldmappingResponse)](../../models/operations/getunifiedfieldmappingresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_unified_fieldmappings

List field mappings

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listUnifiedFieldmappings" method="get" path="/unified/fieldmapping" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListUnifiedFieldmappingsRequest.new
res = s.fieldmapping.list_unified_fieldmappings(request: req)

unless res.fieldmappings.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                         | Type                                                                                                              | Required                                                                                                          | Description                                                                                                       |
| ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                         | [Models::Operations::ListUnifiedFieldmappingsRequest](../../models/operations/listunifiedfieldmappingsrequest.md) | :heavy_check_mark:                                                                                                | The request object to use for the request.                                                                        |

### Response

**[T.nilable(Models::Operations::ListUnifiedFieldmappingsResponse)](../../models/operations/listunifiedfieldmappingsresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_unified_fieldmapping

Update field mappings

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchUnifiedFieldmapping" method="patch" path="/unified/fieldmapping/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.fieldmapping.patch_unified_fieldmapping(fieldmapping: Models::Shared::Fieldmapping.new(
  integration_type: '<value>',
  mappings: [],
  object_type: Models::Shared::FieldmappingObjectType::FORMS_FORM
), id: '<id>')

unless res.fieldmapping.nil?
  # handle response
end

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `fieldmapping`                                                      | [Models::Shared::Fieldmapping](../../models/shared/fieldmapping.md) | :heavy_check_mark:                                                  | N/A                                                                 |
| `id`                                                                | *::String*                                                          | :heavy_check_mark:                                                  | ID of the Fieldmapping                                              |

### Response

**[T.nilable(Models::Operations::PatchUnifiedFieldmappingResponse)](../../models/operations/patchunifiedfieldmappingresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## remove_unified_fieldmapping

Remove field mappings

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removeUnifiedFieldmapping" method="delete" path="/unified/fieldmapping/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.fieldmapping.remove_unified_fieldmapping(id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter              | Type                   | Required               | Description            |
| ---------------------- | ---------------------- | ---------------------- | ---------------------- |
| `id`                   | *::String*             | :heavy_check_mark:     | ID of the Fieldmapping |

### Response

**[T.nilable(Models::Operations::RemoveUnifiedFieldmappingResponse)](../../models/operations/removeunifiedfieldmappingresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_unified_fieldmapping

Update field mappings

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateUnifiedFieldmapping" method="put" path="/unified/fieldmapping/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.fieldmapping.update_unified_fieldmapping(fieldmapping: Models::Shared::Fieldmapping.new(
  integration_type: '<value>',
  mappings: [],
  object_type: Models::Shared::FieldmappingObjectType::GENAI_EMBEDDING
), id: '<id>')

unless res.fieldmapping.nil?
  # handle response
end

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `fieldmapping`                                                      | [Models::Shared::Fieldmapping](../../models/shared/fieldmapping.md) | :heavy_check_mark:                                                  | N/A                                                                 |
| `id`                                                                | *::String*                                                          | :heavy_check_mark:                                                  | ID of the Fieldmapping                                              |

### Response

**[T.nilable(Models::Operations::UpdateUnifiedFieldmappingResponse)](../../models/operations/updateunifiedfieldmappingresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |