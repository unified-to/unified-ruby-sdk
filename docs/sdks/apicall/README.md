# Apicall

## Overview

### Available Operations

* [get_unified_apicall](#get_unified_apicall) - Retrieve specific API Call by its ID
* [list_unified_apicalls](#list_unified_apicalls) - Returns API Calls
* [list_unified_apicallusages](#list_unified_apicallusages) - Returns API call usage

## get_unified_apicall

Retrieve specific API Call by its ID

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getUnifiedApicall" method="get" path="/unified/apicall/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.apicall.get_unified_apicall(id: '<id>')

unless res.api_call.nil?
  # handle response
end

```

### Parameters

| Parameter          | Type               | Required           | Description        |
| ------------------ | ------------------ | ------------------ | ------------------ |
| `id`               | *::String*         | :heavy_check_mark: | ID of the Apicall  |

### Response

**[T.nilable(Models::Operations::GetUnifiedApicallResponse)](../../models/operations/getunifiedapicallresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_unified_apicalls

Returns API Calls

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listUnifiedApicalls" method="get" path="/unified/apicall" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListUnifiedApicallsRequest.new
res = s.apicall.list_unified_apicalls(request: req)

unless res.api_calls.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                               | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `request`                                                                                               | [Models::Operations::ListUnifiedApicallsRequest](../../models/operations/listunifiedapicallsrequest.md) | :heavy_check_mark:                                                                                      | The request object to use for the request.                                                              |

### Response

**[T.nilable(Models::Operations::ListUnifiedApicallsResponse)](../../models/operations/listunifiedapicallsresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_unified_apicallusages

Counts the API calls of your workspace (billable, non-billable and total) between two dates, grouped by environment, by day or by both, for one environment or for every environment the API key can access. Use it to see, or bill for, the usage of each environment. Dates are counted as whole UTC days, and the response shows the days used (gte and lte). The range is limited to 92 days.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listUnifiedApicallusages" method="get" path="/unified/apicallusage" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.apicall.list_unified_apicallusages(gte: '<value>', lte: '<value>')

unless res.api_call_usage.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                       | Type                                                                                                            | Required                                                                                                        | Description                                                                                                     |
| --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `gte`                                                                                                           | *::String*                                                                                                      | :heavy_check_mark:                                                                                              | First day to count (e.g. 2026-11-01). Dates are counted as whole UTC days, and the response shows the days used |
| `lte`                                                                                                           | *::String*                                                                                                      | :heavy_check_mark:                                                                                              | Last day to count, inclusive (e.g. 2026-11-30). At most 92 days after gte                                       |
| `env`                                                                                                           | *T.nilable(::String)*                                                                                           | :heavy_minus_sign:                                                                                              | Only this environment. Without it, every environment the API key can access is returned                         |
| `group_by`                                                                                                      | *T.nilable(::String)*                                                                                           | :heavy_minus_sign:                                                                                              | Comma-separated list of groupings: environment (default), day. One row is returned per combination              |

### Response

**[T.nilable(Models::Operations::ListUnifiedApicallusagesResponse)](../../models/operations/listunifiedapicallusagesresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |