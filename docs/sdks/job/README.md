# Job

## Overview

### Available Operations

* [create_ats_job](#create_ats_job) - Create a job
* [create_hris_job](#create_hris_job) - Create a job
* [get_ats_job](#get_ats_job) - Retrieve a job
* [get_hris_job](#get_hris_job) - Retrieve a job
* [list_ats_jobs](#list_ats_jobs) - List all jobs
* [list_hris_jobs](#list_hris_jobs) - List all jobs
* [patch_ats_job](#patch_ats_job) - Update a job
* [patch_hris_job](#patch_hris_job) - Update a job
* [remove_ats_job](#remove_ats_job) - Remove a job
* [remove_hris_job](#remove_hris_job) - Remove a job
* [update_ats_job](#update_ats_job) - Update a job
* [update_hris_job](#update_hris_job) - Update a job

## create_ats_job

Creates a AtsJob. Provide the unified AtsJob fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AtsJob.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createAtsJob" method="post" path="/ats/{connection_id}/job" example="ats_job" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.job.create_ats_job(ats_job: Models::Shared::AtsJob.new(
  addresses: [
    Models::Shared::AtsAddress.new(
      address1: '458 E 8th Street',
      city: 'Visalia',
      country_code: 'US',
      postal_code: '60669-0678',
      region: 'Oregon',
      region_code: 'DE'
    ),
  ],
  compensation: [
    Models::Shared::AtsCompensation.new(
      currency: 'GBP',
      frequency: Models::Shared::Frequency::DAY,
      max: 174_303.0,
      min: 174_042.0,
      type: Models::Shared::AtsCompensationType::BONUS
    ),
    Models::Shared::AtsCompensation.new(
      currency: 'KMF',
      frequency: Models::Shared::Frequency::MONTH,
      max: 171_171.0,
      min: 151_975.0,
      type: Models::Shared::AtsCompensationType::SALARY
    ),
  ],
  created_at: DateTime.iso8601('2023-06-16T12:51:44.518Z'),
  description: 'Senior',
  employment_type: Models::Shared::EmploymentType::FREELANCE,
  fees: [
    Models::Shared::AtsFee.new(
      amount: 35_146.0,
      currency: 'AFN',
      type: Models::Shared::AtsFeeType::CONTINGENCY
    ),
  ],
  hiring_managers: [],
  id: '803c3120-ebf8-45d0-8116-e57c761db745',
  industry: 'Refined Ceramic Keyboard',
  language_locale: 'en',
  metadata: [
    Models::Shared::AtsMetadata.new(
      extra_data: {
        'display_name' => 'Custom Property',
      },
      format: Models::Shared::AtsMetadataFormat::TEXT,
      id: '6c185e1b-85ad-436d-a5f8-4d67c136c643',
      namespace: 'custom',
      slug: 'custom_property',
      value: 'cursus'
    ),
  ],
  minimum_degree: 'Bachelor',
  minimum_experience_years: 3.0,
  name: 'Senior Interactions Developer',
  number_of_openings: 1.0,
  openings: [
    Models::Shared::AtsJobOpening.new(
      close_reason: 'Tolero aequus tamquam inflammatio asporto canis vinitor utrum.',
      opened_at: DateTime.iso8601('2026-08-03T18:55:58.277Z'),
      status: Models::Shared::AtsJobOpeningStatus::OPEN
    ),
  ],
  postings: [
    Models::Shared::AtsJobPosting.new(
      address: Models::Shared::PropertyAtsJobPostingAddress.new(
        address1: '295 First Street',
        city: 'East Agustinton',
        country_code: 'US',
        postal_code: '57059',
        region: 'Utah',
        region_code: 'NE'
      ),
      created_at: DateTime.iso8601('2026-09-30T19:10:46.731Z'),
      description: 'Sublime.',
      id: '27f54c88-e480-42c7-9b90-fae664d3ee85',
      is_active: false,
      location: '5699 Purdy Motorway',
      name: 'Legacy Implementation Orchestrator',
      posting_url: 'https://elementary-privilege.com/',
      updated_at: DateTime.iso8601('2026-10-28T11:35:56.337Z')
    ),
  ],
  public_job_urls: [
    'https://parched-dash.info',
    'https://mild-midwife.org/',
  ],
  questions: [
    Models::Shared::AtsJobQuestion.new(
      description: 'Capitulus.',
      id: '698adb7e-883f-45d3-827b-8d86da64ecb7',
      max_length: 214.0,
      min_length: 1.0,
      options: [
        'aetas',
        'vado',
      ],
      prompt: 'Agnosco tendo.',
      question: 'Deporto tolero.',
      required: true,
      type: Models::Shared::AtsJobQuestionType::TEXT
    ),
    Models::Shared::AtsJobQuestion.new(
      id: '23bba4e4-ca8c-4080-b74f-a7ce7465e007',
      max_length: 309.0,
      min_length: 1.0,
      options: [
        'sodalitas',
      ],
      prompt: 'Supra veritatis.',
      question: 'Maxime tres tergiversatio tactus vehemens architecto ab nam defetiscor.',
      required: false,
      type: Models::Shared::AtsJobQuestionType::TEXT
    ),
    Models::Shared::AtsJobQuestion.new(
      description: 'Confero trepide.',
      id: '9833c4a5-39ec-4d69-ae91-8607b7ba77a4',
      max_length: 428.0,
      min_length: 1.0,
      options: [
        'censura',
      ],
      prompt: 'Taceo rem compello spectaculum mollitia arcus compello.',
      question: 'Attonbitus reprehenderit voro depono constans vehemens.',
      required: false,
      type: Models::Shared::AtsJobQuestionType::TEXT
    ),
  ],
  skills: [
    'similique',
    'absque',
  ],
  status: Models::Shared::AtsJobStatus::ARCHIVED,
  summary: 'Contra damno desolo suadeo utrimque cresco aetas turpis.',
  updated_at: DateTime.iso8601('2026-04-20T01:03:53.878Z')
), connection_id: '<id>')

unless res.ats_job.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ats_job`                                                                                                                                        | [Models::Shared::AtsJob](../../models/shared/atsjob.md)                                                                                          | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreateAtsJobQueryParamFields](../../models/operations/createatsjobqueryparamfields.md)>                            | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreateAtsJobResponse)](../../models/operations/createatsjobresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## create_hris_job

Creates a HrisJob. Provide the unified HrisJob fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created HrisJob.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createHrisJob" method="post" path="/hris/{connection_id}/job" example="hris_job" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.job.create_hris_job(hris_job: Models::Shared::HrisJob.new(
  code: 'P-54753',
  created_at: DateTime.iso8601('2020-10-28T01:13:19.491Z'),
  description: 'Bonus vobis creator tabella callide cavus triumphus caveo abbas patria.',
  employment_type: Models::Shared::HrisJobEmploymentType::FREELANCE,
  id: 'cca1c6ff-db80-494c-b50c-8d67840393cd',
  is_active: false,
  metadata: [],
  name: 'Customer Security Assistant',
  updated_at: DateTime.iso8601('2023-02-23T08:37:39.890Z')
), connection_id: '<id>')

unless res.hris_job.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `hris_job`                                                                                                                                       | [Models::Shared::HrisJob](../../models/shared/hrisjob.md)                                                                                        | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreateHrisJobQueryParamFields](../../models/operations/createhrisjobqueryparamfields.md)>                          | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreateHrisJobResponse)](../../models/operations/createhrisjobresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_ats_job

Retrieves a single AtsJob by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getAtsJob" method="get" path="/ats/{connection_id}/job/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.job.get_ats_job(connection_id: '<id>', id: '<id>')

unless res.ats_job.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Job                                                                                                                                    |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetAtsJobQueryParamFields](../../models/operations/getatsjobqueryparamfields.md)>                                  | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetAtsJobResponse)](../../models/operations/getatsjobresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_hris_job

Retrieves a single HrisJob by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getHrisJob" method="get" path="/hris/{connection_id}/job/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.job.get_hris_job(connection_id: '<id>', id: '<id>')

unless res.hris_job.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Job                                                                                                                                    |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetHrisJobQueryParamFields](../../models/operations/gethrisjobqueryparamfields.md)>                                | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetHrisJobResponse)](../../models/operations/gethrisjobresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_ats_jobs

Returns a list of AtsJobs. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listAtsJobs" method="get" path="/ats/{connection_id}/job" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListAtsJobsRequest.new(
  connection_id: '<id>'
)
res = s.job.list_ats_jobs(request: req)

unless res.ats_jobs.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [Models::Operations::ListAtsJobsRequest](../../models/operations/listatsjobsrequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[T.nilable(Models::Operations::ListAtsJobsResponse)](../../models/operations/listatsjobsresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_hris_jobs

Returns a list of HrisJobs. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listHrisJobs" method="get" path="/hris/{connection_id}/job" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListHrisJobsRequest.new(
  connection_id: '<id>'
)
res = s.job.list_hris_jobs(request: req)

unless res.hris_jobs.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [Models::Operations::ListHrisJobsRequest](../../models/operations/listhrisjobsrequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[T.nilable(Models::Operations::ListHrisJobsResponse)](../../models/operations/listhrisjobsresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_ats_job

Updates the AtsJob identified by `id`. Provide the unified AtsJob fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchAtsJob" method="patch" path="/ats/{connection_id}/job/{id}" example="ats_job" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchAtsJobRequest.new(
  ats_job: Models::Shared::AtsJob.new(
    addresses: [
      Models::Shared::AtsAddress.new(
        address1: '458 E 8th Street',
        city: 'Visalia',
        country_code: 'US',
        postal_code: '60669-0678',
        region: 'Oregon',
        region_code: 'DE'
      ),
    ],
    compensation: [
      Models::Shared::AtsCompensation.new(
        currency: 'GBP',
        frequency: Models::Shared::Frequency::DAY,
        max: 174_303.0,
        min: 174_042.0,
        type: Models::Shared::AtsCompensationType::BONUS
      ),
      Models::Shared::AtsCompensation.new(
        currency: 'KMF',
        frequency: Models::Shared::Frequency::MONTH,
        max: 171_171.0,
        min: 151_975.0,
        type: Models::Shared::AtsCompensationType::SALARY
      ),
    ],
    created_at: DateTime.iso8601('2023-06-16T12:51:44.518Z'),
    description: 'Senior',
    employment_type: Models::Shared::EmploymentType::FREELANCE,
    fees: [
      Models::Shared::AtsFee.new(
        amount: 35_146.0,
        currency: 'AFN',
        type: Models::Shared::AtsFeeType::CONTINGENCY
      ),
    ],
    hiring_managers: [],
    id: '9485a925-8cf9-4a66-a4ee-57bdde944141',
    industry: 'Refined Ceramic Keyboard',
    language_locale: 'en',
    metadata: [
      Models::Shared::AtsMetadata.new(
        extra_data: {
          'display_name' => 'Custom Property',
        },
        format: Models::Shared::AtsMetadataFormat::TEXT,
        id: 'c34c4918-8ab8-42ff-8226-ca773a45a66c',
        namespace: 'custom',
        slug: 'custom_property',
        value: 'cursus'
      ),
    ],
    minimum_degree: 'Bachelor',
    minimum_experience_years: 3.0,
    name: 'Senior Interactions Developer',
    number_of_openings: 1.0,
    openings: [
      Models::Shared::AtsJobOpening.new(
        close_reason: 'Tolero aequus tamquam inflammatio asporto canis vinitor utrum.',
        opened_at: DateTime.iso8601('2026-08-03T18:55:58.291Z'),
        status: Models::Shared::AtsJobOpeningStatus::OPEN
      ),
    ],
    postings: [
      Models::Shared::AtsJobPosting.new(
        address: Models::Shared::PropertyAtsJobPostingAddress.new(
          address1: '295 First Street',
          city: 'East Agustinton',
          country_code: 'US',
          postal_code: '57059',
          region: 'Utah',
          region_code: 'NE'
        ),
        created_at: DateTime.iso8601('2026-09-30T19:10:46.746Z'),
        description: 'Sublime.',
        id: '8e21cdb7-b763-4d46-be4f-fc3804f3b386',
        is_active: false,
        location: '5699 Purdy Motorway',
        name: 'Legacy Implementation Orchestrator',
        posting_url: 'https://elementary-privilege.com/',
        updated_at: DateTime.iso8601('2026-10-28T11:35:56.352Z')
      ),
    ],
    public_job_urls: [
      'https://parched-dash.info',
      'https://mild-midwife.org/',
    ],
    questions: [
      Models::Shared::AtsJobQuestion.new(
        description: 'Capitulus.',
        id: '39e9c98c-2e93-4d55-8722-d5e442b82af3',
        max_length: 214.0,
        min_length: 1.0,
        options: [
          'aetas',
          'vado',
        ],
        prompt: 'Agnosco tendo.',
        question: 'Deporto tolero.',
        required: true,
        type: Models::Shared::AtsJobQuestionType::TEXT
      ),
      Models::Shared::AtsJobQuestion.new(
        id: 'af3bd6aa-f68a-4872-a6cd-4772ea1fe671',
        max_length: 309.0,
        min_length: 1.0,
        options: [
          'sodalitas',
        ],
        prompt: 'Supra veritatis.',
        question: 'Maxime tres tergiversatio tactus vehemens architecto ab nam defetiscor.',
        required: false,
        type: Models::Shared::AtsJobQuestionType::TEXT
      ),
      Models::Shared::AtsJobQuestion.new(
        description: 'Confero trepide.',
        id: '6c93a83e-9cd3-4771-8996-3be14081815d',
        max_length: 428.0,
        min_length: 1.0,
        options: [
          'censura',
        ],
        prompt: 'Taceo rem compello spectaculum mollitia arcus compello.',
        question: 'Attonbitus reprehenderit voro depono constans vehemens.',
        required: false,
        type: Models::Shared::AtsJobQuestionType::TEXT
      ),
    ],
    skills: [
      'similique',
      'absque',
    ],
    status: Models::Shared::AtsJobStatus::ARCHIVED,
    summary: 'Contra damno desolo suadeo utrimque cresco aetas turpis.',
    updated_at: DateTime.iso8601('2026-04-20T01:03:53.891Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.job.patch_ats_job(request: req)

unless res.ats_job.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [Models::Operations::PatchAtsJobRequest](../../models/operations/patchatsjobrequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[T.nilable(Models::Operations::PatchAtsJobResponse)](../../models/operations/patchatsjobresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_hris_job

Updates the HrisJob identified by `id`. Provide the unified HrisJob fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchHrisJob" method="patch" path="/hris/{connection_id}/job/{id}" example="hris_job" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchHrisJobRequest.new(
  hris_job: Models::Shared::HrisJob.new(
    code: 'P-54753',
    created_at: DateTime.iso8601('2020-10-28T01:13:19.491Z'),
    description: 'Bonus vobis creator tabella callide cavus triumphus caveo abbas patria.',
    employment_type: Models::Shared::HrisJobEmploymentType::FREELANCE,
    id: 'b8300cd2-7449-400f-8ba6-b3343f593ec7',
    is_active: false,
    metadata: [],
    name: 'Customer Security Assistant',
    updated_at: DateTime.iso8601('2023-02-23T08:37:39.905Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.job.patch_hris_job(request: req)

unless res.hris_job.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [Models::Operations::PatchHrisJobRequest](../../models/operations/patchhrisjobrequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[T.nilable(Models::Operations::PatchHrisJobResponse)](../../models/operations/patchhrisjobresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## remove_ats_job

Deletes the AtsJob identified by `id`.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removeAtsJob" method="delete" path="/ats/{connection_id}/job/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.job.remove_ats_job(connection_id: '<id>', id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                                          | Required                                                                                                                                                                                                                                      | Description                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connection_id`                                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the connection                                                                                                                                                                                                                          |
| `id`                                                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the Job                                                                                                                                                                                                                                 |
| `notify`                                                                                                                                                                                                                                      | *T.nilable(T::Boolean)*                                                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                            | Whether to notify the people or systems attached to this resource (e.g. a calendar event's attendees) about its deletion. Only applies where the integration supports it; ignored otherwise. When omitted, the integration's default applies. |

### Response

**[T.nilable(Models::Operations::RemoveAtsJobResponse)](../../models/operations/removeatsjobresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## remove_hris_job

Deletes the HrisJob identified by `id`.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removeHrisJob" method="delete" path="/hris/{connection_id}/job/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.job.remove_hris_job(connection_id: '<id>', id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                                          | Required                                                                                                                                                                                                                                      | Description                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connection_id`                                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the connection                                                                                                                                                                                                                          |
| `id`                                                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the Job                                                                                                                                                                                                                                 |
| `notify`                                                                                                                                                                                                                                      | *T.nilable(T::Boolean)*                                                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                            | Whether to notify the people or systems attached to this resource (e.g. a calendar event's attendees) about its deletion. Only applies where the integration supports it; ignored otherwise. When omitted, the integration's default applies. |

### Response

**[T.nilable(Models::Operations::RemoveHrisJobResponse)](../../models/operations/removehrisjobresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_ats_job

Updates the AtsJob identified by `id`. Provide the unified AtsJob fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateAtsJob" method="put" path="/ats/{connection_id}/job/{id}" example="ats_job" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdateAtsJobRequest.new(
  ats_job: Models::Shared::AtsJob.new(
    addresses: [
      Models::Shared::AtsAddress.new(
        address1: '458 E 8th Street',
        city: 'Visalia',
        country_code: 'US',
        postal_code: '60669-0678',
        region: 'Oregon',
        region_code: 'DE'
      ),
    ],
    compensation: [
      Models::Shared::AtsCompensation.new(
        currency: 'GBP',
        frequency: Models::Shared::Frequency::DAY,
        max: 174_303.0,
        min: 174_042.0,
        type: Models::Shared::AtsCompensationType::BONUS
      ),
      Models::Shared::AtsCompensation.new(
        currency: 'KMF',
        frequency: Models::Shared::Frequency::MONTH,
        max: 171_171.0,
        min: 151_975.0,
        type: Models::Shared::AtsCompensationType::SALARY
      ),
    ],
    created_at: DateTime.iso8601('2023-06-16T12:51:44.518Z'),
    description: 'Senior',
    employment_type: Models::Shared::EmploymentType::FREELANCE,
    fees: [
      Models::Shared::AtsFee.new(
        amount: 35_146.0,
        currency: 'AFN',
        type: Models::Shared::AtsFeeType::CONTINGENCY
      ),
    ],
    hiring_managers: [],
    id: '9485a925-8cf9-4a66-a4ee-57bdde944141',
    industry: 'Refined Ceramic Keyboard',
    language_locale: 'en',
    metadata: [
      Models::Shared::AtsMetadata.new(
        extra_data: {
          'display_name' => 'Custom Property',
        },
        format: Models::Shared::AtsMetadataFormat::TEXT,
        id: 'c34c4918-8ab8-42ff-8226-ca773a45a66c',
        namespace: 'custom',
        slug: 'custom_property',
        value: 'cursus'
      ),
    ],
    minimum_degree: 'Bachelor',
    minimum_experience_years: 3.0,
    name: 'Senior Interactions Developer',
    number_of_openings: 1.0,
    openings: [
      Models::Shared::AtsJobOpening.new(
        close_reason: 'Tolero aequus tamquam inflammatio asporto canis vinitor utrum.',
        opened_at: DateTime.iso8601('2026-08-03T18:55:58.291Z'),
        status: Models::Shared::AtsJobOpeningStatus::OPEN
      ),
    ],
    postings: [
      Models::Shared::AtsJobPosting.new(
        address: Models::Shared::PropertyAtsJobPostingAddress.new(
          address1: '295 First Street',
          city: 'East Agustinton',
          country_code: 'US',
          postal_code: '57059',
          region: 'Utah',
          region_code: 'NE'
        ),
        created_at: DateTime.iso8601('2026-09-30T19:10:46.746Z'),
        description: 'Sublime.',
        id: '8e21cdb7-b763-4d46-be4f-fc3804f3b386',
        is_active: false,
        location: '5699 Purdy Motorway',
        name: 'Legacy Implementation Orchestrator',
        posting_url: 'https://elementary-privilege.com/',
        updated_at: DateTime.iso8601('2026-10-28T11:35:56.352Z')
      ),
    ],
    public_job_urls: [
      'https://parched-dash.info',
      'https://mild-midwife.org/',
    ],
    questions: [
      Models::Shared::AtsJobQuestion.new(
        description: 'Capitulus.',
        id: '39e9c98c-2e93-4d55-8722-d5e442b82af3',
        max_length: 214.0,
        min_length: 1.0,
        options: [
          'aetas',
          'vado',
        ],
        prompt: 'Agnosco tendo.',
        question: 'Deporto tolero.',
        required: true,
        type: Models::Shared::AtsJobQuestionType::TEXT
      ),
      Models::Shared::AtsJobQuestion.new(
        id: 'af3bd6aa-f68a-4872-a6cd-4772ea1fe671',
        max_length: 309.0,
        min_length: 1.0,
        options: [
          'sodalitas',
        ],
        prompt: 'Supra veritatis.',
        question: 'Maxime tres tergiversatio tactus vehemens architecto ab nam defetiscor.',
        required: false,
        type: Models::Shared::AtsJobQuestionType::TEXT
      ),
      Models::Shared::AtsJobQuestion.new(
        description: 'Confero trepide.',
        id: '6c93a83e-9cd3-4771-8996-3be14081815d',
        max_length: 428.0,
        min_length: 1.0,
        options: [
          'censura',
        ],
        prompt: 'Taceo rem compello spectaculum mollitia arcus compello.',
        question: 'Attonbitus reprehenderit voro depono constans vehemens.',
        required: false,
        type: Models::Shared::AtsJobQuestionType::TEXT
      ),
    ],
    skills: [
      'similique',
      'absque',
    ],
    status: Models::Shared::AtsJobStatus::ARCHIVED,
    summary: 'Contra damno desolo suadeo utrimque cresco aetas turpis.',
    updated_at: DateTime.iso8601('2026-04-20T01:03:53.891Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.job.update_ats_job(request: req)

unless res.ats_job.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [Models::Operations::UpdateAtsJobRequest](../../models/operations/updateatsjobrequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[T.nilable(Models::Operations::UpdateAtsJobResponse)](../../models/operations/updateatsjobresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_hris_job

Updates the HrisJob identified by `id`. Provide the unified HrisJob fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateHrisJob" method="put" path="/hris/{connection_id}/job/{id}" example="hris_job" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdateHrisJobRequest.new(
  hris_job: Models::Shared::HrisJob.new(
    code: 'P-54753',
    created_at: DateTime.iso8601('2020-10-28T01:13:19.491Z'),
    description: 'Bonus vobis creator tabella callide cavus triumphus caveo abbas patria.',
    employment_type: Models::Shared::HrisJobEmploymentType::FREELANCE,
    id: 'b8300cd2-7449-400f-8ba6-b3343f593ec7',
    is_active: false,
    metadata: [],
    name: 'Customer Security Assistant',
    updated_at: DateTime.iso8601('2023-02-23T08:37:39.905Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.job.update_hris_job(request: req)

unless res.hris_job.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [Models::Operations::UpdateHrisJobRequest](../../models/operations/updatehrisjobrequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[T.nilable(Models::Operations::UpdateHrisJobResponse)](../../models/operations/updatehrisjobresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |