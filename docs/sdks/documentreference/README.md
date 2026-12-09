# Documentreference

## Overview

### Available Operations

* [get_fhir_documentreference](#get_fhir_documentreference) - Read a DocumentReference
* [list_fhir_documentreferences](#list_fhir_documentreferences) - Search DocumentReference resources

## get_fhir_documentreference

Responses use the application/fhir+json media type; errors are OperationOutcome resources. Read-only (FHIR R4 4.0.1).

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getFhirDocumentreference" method="get" path="/fhir/{connection_id}/DocumentReference/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.documentreference.get_fhir_documentreference(connection_id: '<id>', id: '<id>')

unless res.fhir_document_reference.nil?
  # handle response
end

```

### Parameters

| Parameter                   | Type                        | Required                    | Description                 |
| --------------------------- | --------------------------- | --------------------------- | --------------------------- |
| `connection_id`             | *::String*                  | :heavy_check_mark:          | ID of the connection        |
| `id`                        | *::String*                  | :heavy_check_mark:          | ID of the Documentreference |

### Response

**[T.nilable(Models::Operations::GetFhirDocumentreferenceResponse)](../../models/operations/getfhirdocumentreferenceresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_fhir_documentreferences

Returns a searchset Bundle; follow its next link for more pages. Responses use the application/fhir+json media type; errors are OperationOutcome resources. Read-only (FHIR R4 4.0.1).

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listFhirDocumentreferences" method="get" path="/fhir/{connection_id}/DocumentReference" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListFhirDocumentreferencesRequest.new(
  connection_id: '<id>'
)
res = s.documentreference.list_fhir_documentreferences(request: req)

unless res.fhir_bundle.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                             | Type                                                                                                                  | Required                                                                                                              | Description                                                                                                           |
| --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                             | [Models::Operations::ListFhirDocumentreferencesRequest](../../models/operations/listfhirdocumentreferencesrequest.md) | :heavy_check_mark:                                                                                                    | The request object to use for the request.                                                                            |

### Response

**[T.nilable(Models::Operations::ListFhirDocumentreferencesResponse)](../../models/operations/listfhirdocumentreferencesresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |