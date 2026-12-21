# Assessment

## Overview

### Available Operations

* [create_assessment_order](#create_assessment_order) - Create an order
* [create_assessment_package](#create_assessment_package) - Create an assessment package
* [get_assessment_order](#get_assessment_order) - Retrieve an order
* [get_assessment_package](#get_assessment_package) - Get an assessment package
* [list_assessment_packages](#list_assessment_packages) - List assessment packages
* [patch_assessment_order](#patch_assessment_order) - Update an order
* [patch_assessment_package](#patch_assessment_package) - Update an assessment package
* [remove_assessment_package](#remove_assessment_package) - Delete an assessment package
* [update_assessment_order](#update_assessment_order) - Update an order
* [update_assessment_package](#update_assessment_package) - Update an assessment package

## create_assessment_order

Creates a AssessmentOrder. Provide the unified AssessmentOrder fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AssessmentOrder.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createAssessmentOrder" method="post" path="/assessment/{connection_id}/order" example="assessment_order" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.assessment.create_assessment_order(assessment_order: Models::Shared::AssessmentOrder.new(
  connection_id: '',
  created_at: DateTime.iso8601('2021-09-18T10:33:57.803Z'),
  id: 'fef536d4-548b-4525-80e5-641731995e9b',
  metadata: [],
  parameters: [],
  profile_addresses: [],
  profile_date_of_birth: '1989-07-22T16:18:37.650Z',
  profile_emails: [
    'jordan.braun@icloud.com',
  ],
  profile_first_name: 'Jordan',
  profile_gender: Models::Shared::ProfileGender::NON_BINARY,
  profile_last_name: 'Braun',
  profile_name: 'Jordan Braun',
  profile_resume_url: 'https://astonishing-bug.com/',
  profile_social_media_urls: [],
  profile_telephones: [
    '322.658.2806 x3159',
  ],
  reference: 'calcar',
  response_attributes: [],
  response_details: [],
  response_download_urls: [],
  response_max_score: 84.0,
  response_score: 82.0,
  response_status: Models::Shared::ResponseStatus::REJECTED,
  response_url: 'https://nervous-daughter.info/',
  status: Models::Shared::AssessmentOrderStatus::REJECTED,
  target_url: 'https://idolized-suv.info',
  updated_at: DateTime.iso8601('2023-02-10T19:59:12.584Z'),
  workspace_id: '<id>'
), connection_id: '<id>')

unless res.assessment_order.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `assessment_order`                                                                                                                               | [Models::Shared::AssessmentOrder](../../models/shared/assessmentorder.md)                                                                        | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreateAssessmentOrderQueryParamFields](../../models/operations/createassessmentorderqueryparamfields.md)>          | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreateAssessmentOrderResponse)](../../models/operations/createassessmentorderresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## create_assessment_package

Create an assessment package

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createAssessmentPackage" method="post" path="/assessment/{connection_id}/package" example="assessment_package" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.assessment.create_assessment_package(assessment_package: Models::Shared::AssessmentPackage.new(
  aliases: [
    'ancilla',
  ],
  created_at: DateTime.iso8601('2022-11-18T19:48:39.433Z'),
  description: 'Urbs tergiversatio admitto summa accusator.',
  has_redirect_url: true,
  has_target_url: false,
  id: '0b819ea7-105b-4675-96b0-c35787b10e23',
  info_url: 'https://unkempt-habit.net',
  integration_types: [
    'tabesco',
  ],
  max_score: 22.0,
  metadata: [],
  name: 'Doloremque vigor surgo tabella cupiditas abduco clarus clamo consectetur averto.',
  needs_ip_address: true,
  parameters: [],
  regions: [],
  tags: [
    'eos',
  ],
  type: Models::Shared::AssessmentPackageType::VIDEO_INTERVIEW,
  updated_at: DateTime.iso8601('2023-10-08T09:46:26.343Z')
), connection_id: '<id>')

unless res.assessment_package.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `assessment_package`                                                          | [Models::Shared::AssessmentPackage](../../models/shared/assessmentpackage.md) | :heavy_check_mark:                                                            | Used by assessment providers to SUBMIT packages to ATS systems                |
| `connection_id`                                                               | *::String*                                                                    | :heavy_check_mark:                                                            | ID of the connection                                                          |

### Response

**[T.nilable(Models::Operations::CreateAssessmentPackageResponse)](../../models/operations/createassessmentpackageresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_assessment_order

Retrieves a single AssessmentOrder by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getAssessmentOrder" method="get" path="/assessment/{connection_id}/order/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.assessment.get_assessment_order(connection_id: '<id>', id: '<id>')

unless res.assessment_order.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Order                                                                                                                                  |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetAssessmentOrderQueryParamFields](../../models/operations/getassessmentorderqueryparamfields.md)>                | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetAssessmentOrderResponse)](../../models/operations/getassessmentorderresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_assessment_package

Get an assessment package

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getAssessmentPackage" method="get" path="/assessment/{connection_id}/package/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.assessment.get_assessment_package(connection_id: '<id>', id: '<id>')

unless res.assessment_package.nil?
  # handle response
end

```

### Parameters

| Parameter            | Type                 | Required             | Description          |
| -------------------- | -------------------- | -------------------- | -------------------- |
| `connection_id`      | *::String*           | :heavy_check_mark:   | ID of the connection |
| `id`                 | *::String*           | :heavy_check_mark:   | ID of the Package    |

### Response

**[T.nilable(Models::Operations::GetAssessmentPackageResponse)](../../models/operations/getassessmentpackageresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_assessment_packages

List assessment packages

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listAssessmentPackages" method="get" path="/assessment/{connection_id}/package" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.assessment.list_assessment_packages(connection_id: '<id>')

unless res.assessment_packages.nil?
  # handle response
end

```

### Parameters

| Parameter            | Type                 | Required             | Description          |
| -------------------- | -------------------- | -------------------- | -------------------- |
| `connection_id`      | *::String*           | :heavy_check_mark:   | ID of the connection |
| `limit`              | *T.nilable(::Float)* | :heavy_minus_sign:   | N/A                  |
| `offset`             | *T.nilable(::Float)* | :heavy_minus_sign:   | N/A                  |

### Response

**[T.nilable(Models::Operations::ListAssessmentPackagesResponse)](../../models/operations/listassessmentpackagesresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_assessment_order

Updates the AssessmentOrder identified by `id`. Provide the unified AssessmentOrder fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchAssessmentOrder" method="patch" path="/assessment/{connection_id}/order/{id}" example="assessment_order" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchAssessmentOrderRequest.new(
  assessment_order: Models::Shared::AssessmentOrder.new(
    connection_id: '',
    created_at: DateTime.iso8601('2021-09-18T10:33:57.803Z'),
    id: 'c791ff72-dbad-4abb-ae0c-190be8cbfa05',
    metadata: [],
    parameters: [],
    profile_addresses: [],
    profile_date_of_birth: '1989-07-22T16:18:37.650Z',
    profile_emails: [
      'jordan.braun@icloud.com',
    ],
    profile_first_name: 'Jordan',
    profile_gender: Models::Shared::ProfileGender::NON_BINARY,
    profile_last_name: 'Braun',
    profile_name: 'Jordan Braun',
    profile_resume_url: 'https://astonishing-bug.com/',
    profile_social_media_urls: [],
    profile_telephones: [
      '322.658.2806 x3159',
    ],
    reference: 'calcar',
    response_attributes: [],
    response_details: [],
    response_download_urls: [],
    response_max_score: 84.0,
    response_score: 82.0,
    response_status: Models::Shared::ResponseStatus::REJECTED,
    response_url: 'https://nervous-daughter.info/',
    status: Models::Shared::AssessmentOrderStatus::REJECTED,
    target_url: 'https://idolized-suv.info',
    updated_at: DateTime.iso8601('2023-02-10T19:59:12.587Z'),
    workspace_id: '<id>'
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.assessment.patch_assessment_order(request: req)

unless res.assessment_order.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                 | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                 | [Models::Operations::PatchAssessmentOrderRequest](../../models/operations/patchassessmentorderrequest.md) | :heavy_check_mark:                                                                                        | The request object to use for the request.                                                                |

### Response

**[T.nilable(Models::Operations::PatchAssessmentOrderResponse)](../../models/operations/patchassessmentorderresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_assessment_package

Update an assessment package

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchAssessmentPackage" method="patch" path="/assessment/{connection_id}/package/{id}" example="assessment_package" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.assessment.patch_assessment_package(assessment_package: Models::Shared::AssessmentPackage.new(
  aliases: [
    'ancilla',
  ],
  created_at: DateTime.iso8601('2022-11-18T19:48:39.433Z'),
  description: 'Urbs tergiversatio admitto summa accusator.',
  has_redirect_url: true,
  has_target_url: false,
  id: '2ce8f524-0a3f-450e-a460-e41567203384',
  info_url: 'https://unkempt-habit.net',
  integration_types: [
    'tabesco',
  ],
  max_score: 22.0,
  metadata: [],
  name: 'Doloremque vigor surgo tabella cupiditas abduco clarus clamo consectetur averto.',
  needs_ip_address: true,
  parameters: [],
  regions: [],
  tags: [
    'eos',
  ],
  type: Models::Shared::AssessmentPackageType::VIDEO_INTERVIEW,
  updated_at: DateTime.iso8601('2023-10-08T09:46:26.345Z')
), connection_id: '<id>', id: '<id>')

unless res.assessment_package.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `assessment_package`                                                          | [Models::Shared::AssessmentPackage](../../models/shared/assessmentpackage.md) | :heavy_check_mark:                                                            | Used by assessment providers to SUBMIT packages to ATS systems                |
| `connection_id`                                                               | *::String*                                                                    | :heavy_check_mark:                                                            | ID of the connection                                                          |
| `id`                                                                          | *::String*                                                                    | :heavy_check_mark:                                                            | ID of the Package                                                             |

### Response

**[T.nilable(Models::Operations::PatchAssessmentPackageResponse)](../../models/operations/patchassessmentpackageresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## remove_assessment_package

Delete an assessment package

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removeAssessmentPackage" method="delete" path="/assessment/{connection_id}/package/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.assessment.remove_assessment_package(connection_id: '<id>', id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter            | Type                 | Required             | Description          |
| -------------------- | -------------------- | -------------------- | -------------------- |
| `connection_id`      | *::String*           | :heavy_check_mark:   | ID of the connection |
| `id`                 | *::String*           | :heavy_check_mark:   | ID of the Package    |

### Response

**[T.nilable(Models::Operations::RemoveAssessmentPackageResponse)](../../models/operations/removeassessmentpackageresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_assessment_order

Updates the AssessmentOrder identified by `id`. Provide the unified AssessmentOrder fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateAssessmentOrder" method="put" path="/assessment/{connection_id}/order/{id}" example="assessment_order" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdateAssessmentOrderRequest.new(
  assessment_order: Models::Shared::AssessmentOrder.new(
    connection_id: '',
    created_at: DateTime.iso8601('2021-09-18T10:33:57.803Z'),
    id: 'c791ff72-dbad-4abb-ae0c-190be8cbfa05',
    metadata: [],
    parameters: [],
    profile_addresses: [],
    profile_date_of_birth: '1989-07-22T16:18:37.650Z',
    profile_emails: [
      'jordan.braun@icloud.com',
    ],
    profile_first_name: 'Jordan',
    profile_gender: Models::Shared::ProfileGender::NON_BINARY,
    profile_last_name: 'Braun',
    profile_name: 'Jordan Braun',
    profile_resume_url: 'https://astonishing-bug.com/',
    profile_social_media_urls: [],
    profile_telephones: [
      '322.658.2806 x3159',
    ],
    reference: 'calcar',
    response_attributes: [],
    response_details: [],
    response_download_urls: [],
    response_max_score: 84.0,
    response_score: 82.0,
    response_status: Models::Shared::ResponseStatus::REJECTED,
    response_url: 'https://nervous-daughter.info/',
    status: Models::Shared::AssessmentOrderStatus::REJECTED,
    target_url: 'https://idolized-suv.info',
    updated_at: DateTime.iso8601('2023-02-10T19:59:12.587Z'),
    workspace_id: '<id>'
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.assessment.update_assessment_order(request: req)

unless res.assessment_order.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                   | [Models::Operations::UpdateAssessmentOrderRequest](../../models/operations/updateassessmentorderrequest.md) | :heavy_check_mark:                                                                                          | The request object to use for the request.                                                                  |

### Response

**[T.nilable(Models::Operations::UpdateAssessmentOrderResponse)](../../models/operations/updateassessmentorderresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_assessment_package

Update an assessment package

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateAssessmentPackage" method="put" path="/assessment/{connection_id}/package/{id}" example="assessment_package" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.assessment.update_assessment_package(assessment_package: Models::Shared::AssessmentPackage.new(
  aliases: [
    'ancilla',
  ],
  created_at: DateTime.iso8601('2022-11-18T19:48:39.433Z'),
  description: 'Urbs tergiversatio admitto summa accusator.',
  has_redirect_url: true,
  has_target_url: false,
  id: '2ce8f524-0a3f-450e-a460-e41567203384',
  info_url: 'https://unkempt-habit.net',
  integration_types: [
    'tabesco',
  ],
  max_score: 22.0,
  metadata: [],
  name: 'Doloremque vigor surgo tabella cupiditas abduco clarus clamo consectetur averto.',
  needs_ip_address: true,
  parameters: [],
  regions: [],
  tags: [
    'eos',
  ],
  type: Models::Shared::AssessmentPackageType::VIDEO_INTERVIEW,
  updated_at: DateTime.iso8601('2023-10-08T09:46:26.345Z')
), connection_id: '<id>', id: '<id>')

unless res.assessment_package.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `assessment_package`                                                          | [Models::Shared::AssessmentPackage](../../models/shared/assessmentpackage.md) | :heavy_check_mark:                                                            | Used by assessment providers to SUBMIT packages to ATS systems                |
| `connection_id`                                                               | *::String*                                                                    | :heavy_check_mark:                                                            | ID of the connection                                                          |
| `id`                                                                          | *::String*                                                                    | :heavy_check_mark:                                                            | ID of the Package                                                             |

### Response

**[T.nilable(Models::Operations::UpdateAssessmentPackageResponse)](../../models/operations/updateassessmentpackageresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |