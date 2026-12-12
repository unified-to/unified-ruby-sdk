# Employee

## Overview

### Available Operations

* [create_hris_employee](#create_hris_employee) - Create an employee
* [get_hris_employee](#get_hris_employee) - Retrieve an employee
* [list_hris_employees](#list_hris_employees) - List all employees
* [patch_hris_employee](#patch_hris_employee) - Update an employee
* [remove_hris_employee](#remove_hris_employee) - Remove an employee
* [update_hris_employee](#update_hris_employee) - Update an employee

## create_hris_employee

Creates a HrisEmployee. Provide the unified HrisEmployee fields in the request body; they are mapped to the provider's API. Returns the created HrisEmployee.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createHrisEmployee" method="post" path="/hris/{connection_id}/employee" example="hris_employee" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.employee.create_hris_employee(hris_employee: Models::Shared::HrisEmployee.new(
  address: Models::Shared::PropertyHrisEmployeeAddress.new(
    address1: '2702 Orlo Lake',
    address2: 'Apt. 163',
    city: 'Emardton',
    country_code: 'US',
    postal_code: '84400-1711',
    region: 'California',
    region_code: 'AZ'
  ),
  bio: 'awareness supporter, grad',
  compensation: [
    Models::Shared::HrisCompensation.new(
      amount: 152_000.0,
      currency: 'USD',
      frequency: Models::Shared::HrisCompensationFrequency::YEAR,
      notes: 'Tergeo laborum laboriosam tutis.',
      start_at: DateTime.iso8601('2019-09-16T15:08:53.262Z'),
      type: Models::Shared::HrisCompensationType::HOURLY
    ),
  ],
  created_at: DateTime.iso8601('2019-09-16T15:08:53.262Z'),
  currency: 'USD',
  date_of_birth: DateTime.iso8601('2001-04-22'),
  emails: [
    Models::Shared::HrisEmail.new(
      email: 'milo.padberg@known-petal.com',
      type: Models::Shared::HrisEmailType::WORK
    ),
  ],
  employee_number: 'Ot169CGuCk',
  employment_status: Models::Shared::EmploymentStatus::ACTIVE,
  employment_type: Models::Shared::HrisEmployeeEmploymentType::PART_TIME,
  first_name: 'Milo',
  flsa_status: Models::Shared::FlsaStatus::EXEMPT,
  gender: Models::Shared::HrisEmployeeGender::INTERSEX,
  has_mfa: false,
  hired_at: DateTime.iso8601('2019-09-16T15:08:53.262Z'),
  id: 'be6e6098-f9c0-4de6-821c-376b03342789',
  image_url: 'https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/85.jpg',
  is_i9_verified: false,
  job_level: 'Intermediate',
  language_locale: 'in',
  last_name: 'Padberg',
  locations: [],
  marital_status: Models::Shared::HrisEmployeeMaritalStatus::MARRIED,
  metadata: [
    Models::Shared::HrisMetadata.new(
      extra_data: {
        'display_name' => 'Custom Property',
      },
      format: Models::Shared::HrisMetadataFormat::TEXT,
      id: '0f95db4a-9778-4e1e-9651-443ebcf34386',
      namespace: 'custom',
      slug: 'custom_property',
      value: 'celo'
    ),
  ],
  name: 'Milo Padberg',
  pay_frequency: Models::Shared::PayFrequency::WEEK,
  pronouns: 'she/her',
  relationships: [
    Models::Shared::HrisEmployeerelationship.new(
      emails: [
        Models::Shared::HrisEmail.new(
          email: 'oscar.padberg@gmail.com'
        ),
      ],
      name: 'Oscar Padberg',
      type: Models::Shared::HrisEmployeerelationshipType::SIBLING
    ),
    Models::Shared::HrisEmployeerelationship.new(
      emails: [
        Models::Shared::HrisEmail.new(
          email: 'norene.padberg@outlook.com'
        ),
      ],
      name: 'Norene Padberg',
      type: Models::Shared::HrisEmployeerelationshipType::OTHER
    ),
  ],
  salutation: 'Mr.',
  seniority_started_at: DateTime.iso8601('2019-09-16T15:08:53.262Z'),
  service_started_at: DateTime.iso8601('2019-09-16T15:08:53.262Z'),
  ssn_sin: '578-43-0805',
  storage_quota_allocated: 1_590_710.0,
  storage_quota_available: 7_688_906.0,
  storage_quota_used: 952_356.0,
  telephones: [
    Models::Shared::HrisTelephone.new(
      telephone: '(980) 337-0594',
      type: Models::Shared::HrisTelephoneType::FAX
    ),
  ],
  timeoff_days_total: 17.0,
  timeoff_days_used: 9.0,
  timezone: 'Europe/Ljubljana',
  title: 'Corporate Functionality Executive',
  updated_at: DateTime.iso8601('2023-03-24T01:12:04.353Z'),
  visas: [
    Models::Shared::HrisVisa.new(
      country_code: 'GB',
      expires_at: DateTime.iso8601('2024-12-12'),
      issued_at: DateTime.iso8601('2019-09-16'),
      number: '5IAUGV7U7',
      original_type: 'L-1',
      status: Models::Shared::HrisVisaStatus::ACTIVE,
      type: Models::Shared::HrisVisaType::VISA
    ),
  ]
), connection_id: '<id>')

unless res.hris_employee.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `hris_employee`                                                                                                                                  | [Models::Shared::HrisEmployee](../../models/shared/hrisemployee.md)                                                                              | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreateHrisEmployeeQueryParamFields](../../models/operations/createhrisemployeequeryparamfields.md)>                | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreateHrisEmployeeResponse)](../../models/operations/createhrisemployeeresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_hris_employee

Retrieves a single HrisEmployee by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getHrisEmployee" method="get" path="/hris/{connection_id}/employee/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.employee.get_hris_employee(connection_id: '<id>', id: '<id>')

unless res.hris_employee.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Employee                                                                                                                               |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetHrisEmployeeQueryParamFields](../../models/operations/gethrisemployeequeryparamfields.md)>                      | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetHrisEmployeeResponse)](../../models/operations/gethrisemployeeresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_hris_employees

Returns a list of HrisEmployees. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listHrisEmployees" method="get" path="/hris/{connection_id}/employee" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListHrisEmployeesRequest.new(
  connection_id: '<id>'
)
res = s.employee.list_hris_employees(request: req)

unless res.hris_employees.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                           | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `request`                                                                                           | [Models::Operations::ListHrisEmployeesRequest](../../models/operations/listhrisemployeesrequest.md) | :heavy_check_mark:                                                                                  | The request object to use for the request.                                                          |

### Response

**[T.nilable(Models::Operations::ListHrisEmployeesResponse)](../../models/operations/listhrisemployeesresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_hris_employee

Updates the HrisEmployee identified by `id`. Provide the unified HrisEmployee fields to change in the request body.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchHrisEmployee" method="patch" path="/hris/{connection_id}/employee/{id}" example="hris_employee" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchHrisEmployeeRequest.new(
  hris_employee: Models::Shared::HrisEmployee.new(
    address: Models::Shared::PropertyHrisEmployeeAddress.new(
      address1: '2702 Orlo Lake',
      address2: 'Apt. 163',
      city: 'Emardton',
      country_code: 'US',
      postal_code: '84400-1711',
      region: 'California',
      region_code: 'AZ'
    ),
    bio: 'awareness supporter, grad',
    compensation: [
      Models::Shared::HrisCompensation.new(
        amount: 152_000.0,
        currency: 'USD',
        frequency: Models::Shared::HrisCompensationFrequency::YEAR,
        notes: 'Tergeo laborum laboriosam tutis.',
        start_at: DateTime.iso8601('2019-09-16T15:08:53.262Z'),
        type: Models::Shared::HrisCompensationType::HOURLY
      ),
    ],
    created_at: DateTime.iso8601('2019-09-16T15:08:53.262Z'),
    currency: 'USD',
    date_of_birth: DateTime.iso8601('2001-04-22'),
    emails: [
      Models::Shared::HrisEmail.new(
        email: 'milo.padberg@known-petal.com',
        type: Models::Shared::HrisEmailType::WORK
      ),
    ],
    employee_number: 'Ot169CGuCk',
    employment_status: Models::Shared::EmploymentStatus::ACTIVE,
    employment_type: Models::Shared::HrisEmployeeEmploymentType::PART_TIME,
    first_name: 'Milo',
    flsa_status: Models::Shared::FlsaStatus::EXEMPT,
    gender: Models::Shared::HrisEmployeeGender::INTERSEX,
    has_mfa: false,
    hired_at: DateTime.iso8601('2019-09-16T15:08:53.262Z'),
    id: 'cfe50442-0af7-4f93-a580-3ccb91301fdd',
    image_url: 'https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/85.jpg',
    is_i9_verified: false,
    job_level: 'Intermediate',
    language_locale: 'in',
    last_name: 'Padberg',
    locations: [],
    marital_status: Models::Shared::HrisEmployeeMaritalStatus::MARRIED,
    metadata: [
      Models::Shared::HrisMetadata.new(
        extra_data: {
          'display_name' => 'Custom Property',
        },
        format: Models::Shared::HrisMetadataFormat::TEXT,
        id: '663b9ae0-c1f9-4b5b-8fb2-c77b2724b577',
        namespace: 'custom',
        slug: 'custom_property',
        value: 'celo'
      ),
    ],
    name: 'Milo Padberg',
    pay_frequency: Models::Shared::PayFrequency::WEEK,
    pronouns: 'she/her',
    relationships: [
      Models::Shared::HrisEmployeerelationship.new(
        emails: [
          Models::Shared::HrisEmail.new(
            email: 'oscar.padberg@gmail.com'
          ),
        ],
        name: 'Oscar Padberg',
        type: Models::Shared::HrisEmployeerelationshipType::SIBLING
      ),
      Models::Shared::HrisEmployeerelationship.new(
        emails: [
          Models::Shared::HrisEmail.new(
            email: 'norene.padberg@outlook.com'
          ),
        ],
        name: 'Norene Padberg',
        type: Models::Shared::HrisEmployeerelationshipType::OTHER
      ),
    ],
    salutation: 'Mr.',
    seniority_started_at: DateTime.iso8601('2019-09-16T15:08:53.262Z'),
    service_started_at: DateTime.iso8601('2019-09-16T15:08:53.262Z'),
    ssn_sin: '578-43-0805',
    storage_quota_allocated: 1_590_710.0,
    storage_quota_available: 7_688_906.0,
    storage_quota_used: 952_356.0,
    telephones: [
      Models::Shared::HrisTelephone.new(
        telephone: '(980) 337-0594',
        type: Models::Shared::HrisTelephoneType::FAX
      ),
    ],
    timeoff_days_total: 17.0,
    timeoff_days_used: 9.0,
    timezone: 'Europe/Ljubljana',
    title: 'Corporate Functionality Executive',
    updated_at: DateTime.iso8601('2023-03-24T01:12:04.367Z'),
    visas: [
      Models::Shared::HrisVisa.new(
        country_code: 'GB',
        expires_at: DateTime.iso8601('2024-12-12'),
        issued_at: DateTime.iso8601('2019-09-16'),
        number: '5IAUGV7U7',
        original_type: 'L-1',
        status: Models::Shared::HrisVisaStatus::ACTIVE,
        type: Models::Shared::HrisVisaType::VISA
      ),
    ]
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.employee.patch_hris_employee(request: req)

unless res.hris_employee.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                           | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `request`                                                                                           | [Models::Operations::PatchHrisEmployeeRequest](../../models/operations/patchhrisemployeerequest.md) | :heavy_check_mark:                                                                                  | The request object to use for the request.                                                          |

### Response

**[T.nilable(Models::Operations::PatchHrisEmployeeResponse)](../../models/operations/patchhrisemployeeresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## remove_hris_employee

Deletes the HrisEmployee identified by `id`.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removeHrisEmployee" method="delete" path="/hris/{connection_id}/employee/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.employee.remove_hris_employee(connection_id: '<id>', id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                                          | Required                                                                                                                                                                                                                                      | Description                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connection_id`                                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the connection                                                                                                                                                                                                                          |
| `id`                                                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the Employee                                                                                                                                                                                                                            |
| `notify`                                                                                                                                                                                                                                      | *T.nilable(T::Boolean)*                                                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                            | Whether to notify the people or systems attached to this resource (e.g. a calendar event's attendees) about its deletion. Only applies where the integration supports it; ignored otherwise. When omitted, the integration's default applies. |

### Response

**[T.nilable(Models::Operations::RemoveHrisEmployeeResponse)](../../models/operations/removehrisemployeeresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_hris_employee

Updates the HrisEmployee identified by `id`. Provide the unified HrisEmployee fields to change in the request body.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateHrisEmployee" method="put" path="/hris/{connection_id}/employee/{id}" example="hris_employee" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdateHrisEmployeeRequest.new(
  hris_employee: Models::Shared::HrisEmployee.new(
    address: Models::Shared::PropertyHrisEmployeeAddress.new(
      address1: '2702 Orlo Lake',
      address2: 'Apt. 163',
      city: 'Emardton',
      country_code: 'US',
      postal_code: '84400-1711',
      region: 'California',
      region_code: 'AZ'
    ),
    bio: 'awareness supporter, grad',
    compensation: [
      Models::Shared::HrisCompensation.new(
        amount: 152_000.0,
        currency: 'USD',
        frequency: Models::Shared::HrisCompensationFrequency::YEAR,
        notes: 'Tergeo laborum laboriosam tutis.',
        start_at: DateTime.iso8601('2019-09-16T15:08:53.262Z'),
        type: Models::Shared::HrisCompensationType::HOURLY
      ),
    ],
    created_at: DateTime.iso8601('2019-09-16T15:08:53.262Z'),
    currency: 'USD',
    date_of_birth: DateTime.iso8601('2001-04-22'),
    emails: [
      Models::Shared::HrisEmail.new(
        email: 'milo.padberg@known-petal.com',
        type: Models::Shared::HrisEmailType::WORK
      ),
    ],
    employee_number: 'Ot169CGuCk',
    employment_status: Models::Shared::EmploymentStatus::ACTIVE,
    employment_type: Models::Shared::HrisEmployeeEmploymentType::PART_TIME,
    first_name: 'Milo',
    flsa_status: Models::Shared::FlsaStatus::EXEMPT,
    gender: Models::Shared::HrisEmployeeGender::INTERSEX,
    has_mfa: false,
    hired_at: DateTime.iso8601('2019-09-16T15:08:53.262Z'),
    id: 'cfe50442-0af7-4f93-a580-3ccb91301fdd',
    image_url: 'https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/85.jpg',
    is_i9_verified: false,
    job_level: 'Intermediate',
    language_locale: 'in',
    last_name: 'Padberg',
    locations: [],
    marital_status: Models::Shared::HrisEmployeeMaritalStatus::MARRIED,
    metadata: [
      Models::Shared::HrisMetadata.new(
        extra_data: {
          'display_name' => 'Custom Property',
        },
        format: Models::Shared::HrisMetadataFormat::TEXT,
        id: '663b9ae0-c1f9-4b5b-8fb2-c77b2724b577',
        namespace: 'custom',
        slug: 'custom_property',
        value: 'celo'
      ),
    ],
    name: 'Milo Padberg',
    pay_frequency: Models::Shared::PayFrequency::WEEK,
    pronouns: 'she/her',
    relationships: [
      Models::Shared::HrisEmployeerelationship.new(
        emails: [
          Models::Shared::HrisEmail.new(
            email: 'oscar.padberg@gmail.com'
          ),
        ],
        name: 'Oscar Padberg',
        type: Models::Shared::HrisEmployeerelationshipType::SIBLING
      ),
      Models::Shared::HrisEmployeerelationship.new(
        emails: [
          Models::Shared::HrisEmail.new(
            email: 'norene.padberg@outlook.com'
          ),
        ],
        name: 'Norene Padberg',
        type: Models::Shared::HrisEmployeerelationshipType::OTHER
      ),
    ],
    salutation: 'Mr.',
    seniority_started_at: DateTime.iso8601('2019-09-16T15:08:53.262Z'),
    service_started_at: DateTime.iso8601('2019-09-16T15:08:53.262Z'),
    ssn_sin: '578-43-0805',
    storage_quota_allocated: 1_590_710.0,
    storage_quota_available: 7_688_906.0,
    storage_quota_used: 952_356.0,
    telephones: [
      Models::Shared::HrisTelephone.new(
        telephone: '(980) 337-0594',
        type: Models::Shared::HrisTelephoneType::FAX
      ),
    ],
    timeoff_days_total: 17.0,
    timeoff_days_used: 9.0,
    timezone: 'Europe/Ljubljana',
    title: 'Corporate Functionality Executive',
    updated_at: DateTime.iso8601('2023-03-24T01:12:04.367Z'),
    visas: [
      Models::Shared::HrisVisa.new(
        country_code: 'GB',
        expires_at: DateTime.iso8601('2024-12-12'),
        issued_at: DateTime.iso8601('2019-09-16'),
        number: '5IAUGV7U7',
        original_type: 'L-1',
        status: Models::Shared::HrisVisaStatus::ACTIVE,
        type: Models::Shared::HrisVisaType::VISA
      ),
    ]
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.employee.update_hris_employee(request: req)

unless res.hris_employee.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                             | Type                                                                                                  | Required                                                                                              | Description                                                                                           |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `request`                                                                                             | [Models::Operations::UpdateHrisEmployeeRequest](../../models/operations/updatehrisemployeerequest.md) | :heavy_check_mark:                                                                                    | The request object to use for the request.                                                            |

### Response

**[T.nilable(Models::Operations::UpdateHrisEmployeeResponse)](../../models/operations/updatehrisemployeeresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |