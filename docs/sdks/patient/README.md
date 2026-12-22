# Patient

## Overview

### Available Operations

* [create_healthcare_patient](#create_healthcare_patient) - Create a patient
* [get_fhir_patient](#get_fhir_patient) - Read a Patient
* [get_fhir_patient_dollar_everything](#get_fhir_patient_dollar_everything) - Get patient everything
* [get_healthcare_patient](#get_healthcare_patient) - Retrieve a patient
* [get_healthcare_patient_record](#get_healthcare_patient_record) - Retrieve a patient record
* [list_fhir_patients](#list_fhir_patients) - Search Patient resources
* [list_healthcare_patients](#list_healthcare_patients) - List all patients
* [patch_healthcare_patient](#patch_healthcare_patient) - Update a patient
* [update_healthcare_patient](#update_healthcare_patient) - Update a patient

## create_healthcare_patient

Creates a HealthcarePatient. Provide the unified HealthcarePatient fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created HealthcarePatient.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createHealthcarePatient" method="post" path="/healthcare/{connection_id}/patient" example="healthcare_patient" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.patient.create_healthcare_patient(healthcare_patient: Models::Shared::HealthcarePatient.new(
  address: Models::Shared::PropertyHealthcarePatientAddress.new(
    address1: '3645 Leonardo Place',
    city: 'Estelleland',
    country: 'US',
    postal_code: '99263-6004',
    region: 'New Jersey'
  ),
  birthdate: '1942-01-20',
  contacts: [
    Models::Shared::HealthcarePatientContact.new(
      emails: [],
      name: 'Ambrose Welch',
      relationship: 'Spouse',
      telephones: [
        Models::Shared::HealthcareTelephone.new(
          telephone: '323.524.3947 x89014',
          type: Models::Shared::HealthcareTelephoneType::MOBILE
        ),
      ]
    ),
  ],
  created_at: DateTime.iso8601('2021-06-05T21:08:04.917Z'),
  emails: [
    Models::Shared::HealthcareEmail.new(
      email: 'monroe.bauch@icloud.com',
      type: Models::Shared::HealthcareEmailType::HOME
    ),
  ],
  first_name: 'Monroe',
  gender: Models::Shared::HealthcarePatientGender::FEMALE,
  id: '044fe370-c8f4-4e2e-bf47-24e74f4c7812',
  identifiers: [
    Models::Shared::HealthcareIdentifier.new(
      type: Models::Shared::HealthcareIdentifierType::MRN,
      value: '51559512'
    ),
  ],
  is_active: true,
  is_deceased: false,
  language: 'zh',
  last_name: 'Bauch',
  metadata: [],
  name: 'Monroe Bauch',
  practitioner_ids: [],
  telephones: [
    Models::Shared::HealthcareTelephone.new(
      telephone: '1-555-902-3082 x9590',
      type: Models::Shared::HealthcareTelephoneType::MOBILE
    ),
  ],
  updated_at: DateTime.iso8601('2026-08-19T22:32:03.718Z')
), connection_id: '<id>')

unless res.healthcare_patient.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `healthcare_patient`                                                                                                                             | [Models::Shared::HealthcarePatient](../../models/shared/healthcarepatient.md)                                                                    | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreateHealthcarePatientQueryParamFields](../../models/operations/createhealthcarepatientqueryparamfields.md)>      | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreateHealthcarePatientResponse)](../../models/operations/createhealthcarepatientresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_fhir_patient

Responses use the application/fhir+json media type; errors are OperationOutcome resources. Read-only (FHIR R4 4.0.1).

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getFhirPatient" method="get" path="/fhir/{connection_id}/Patient/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.patient.get_fhir_patient(connection_id: '<id>', id: '<id>')

unless res.fhir_patient.nil?
  # handle response
end

```

### Parameters

| Parameter            | Type                 | Required             | Description          |
| -------------------- | -------------------- | -------------------- | -------------------- |
| `connection_id`      | *::String*           | :heavy_check_mark:   | ID of the connection |
| `id`                 | *::String*           | :heavy_check_mark:   | ID of the Patient    |

### Response

**[T.nilable(Models::Operations::GetFhirPatientResponse)](../../models/operations/getfhirpatientresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_fhir_patient_dollar_everything

The Patient and every resource in its compartment this connection's integration can search by patient, plus the Practitioners they reference, in one searchset Bundle (Patient: search.mode match, the rest: include). Each resource type is searched like the search route (and billed and logged as such), at most 500 resources per type. A resource type that was capped, failed or could not be filtered as asked is reported in an OperationOutcome entry (search.mode outcome) instead of failing the call. Responses use the application/fhir+json media type; errors are OperationOutcome resources. Read-only (FHIR R4 4.0.1).

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getFhirPatient$everything" method="get" path="/fhir/{connection_id}/Patient/{id}/$everything" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::GetFhirPatientDollarEverythingRequest.new(
  connection_id: '<id>',
  id: '<id>'
)
res = s.patient.get_fhir_patient_dollar_everything(request: req)

unless res.fhir_bundle.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                     | Type                                                                                                                          | Required                                                                                                                      | Description                                                                                                                   |
| ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                                     | [Models::Operations::GetFhirPatientDollarEverythingRequest](../../models/operations/getfhirpatientdollareverythingrequest.md) | :heavy_check_mark:                                                                                                            | The request object to use for the request.                                                                                    |

### Response

**[T.nilable(Models::Operations::GetFhirPatientDollarEverythingResponse)](../../models/operations/getfhirpatientdollareverythingresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_healthcare_patient

Retrieves a single HealthcarePatient by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getHealthcarePatient" method="get" path="/healthcare/{connection_id}/patient/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.patient.get_healthcare_patient(connection_id: '<id>', id: '<id>')

unless res.healthcare_patient.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Patient                                                                                                                                |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetHealthcarePatientQueryParamFields](../../models/operations/gethealthcarepatientqueryparamfields.md)>            | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetHealthcarePatientResponse)](../../models/operations/gethealthcarepatientresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_healthcare_patient_record

Returns the patient and their encounters, conditions, allergies, medications, observations, immunizations, documents, procedures, reports, care plans, goals, coverages and appointments in one response. Each object type is read with its own list endpoint (`patient_id` filter), which is billed and logged as a separate API call; this endpoint adds no call of its own. Each object type is read up to 500 items, in at most 10 pages. An object type that the integration doesn't support, that the connection may not read, that was cut off or that failed is listed in `issues` instead of failing the request. `updated_gte`, `start_gte` and `end_lt` only filter the object types whose integration supports that filter on its list endpoint; the other object types are returned unfiltered.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getHealthcarePatientRecord" method="get" path="/healthcare/{connection_id}/patient/{id}/record" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::GetHealthcarePatientRecordRequest.new(
  connection_id: '<id>',
  id: '<id>'
)
res = s.patient.get_healthcare_patient_record(request: req)

unless res.healthcare_patient_record.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                             | Type                                                                                                                  | Required                                                                                                              | Description                                                                                                           |
| --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                             | [Models::Operations::GetHealthcarePatientRecordRequest](../../models/operations/gethealthcarepatientrecordrequest.md) | :heavy_check_mark:                                                                                                    | The request object to use for the request.                                                                            |

### Response

**[T.nilable(Models::Operations::GetHealthcarePatientRecordResponse)](../../models/operations/gethealthcarepatientrecordresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_fhir_patients

Returns a searchset Bundle; follow its next link for more pages. Responses use the application/fhir+json media type; errors are OperationOutcome resources. Read-only (FHIR R4 4.0.1).

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listFhirPatients" method="get" path="/fhir/{connection_id}/Patient" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListFhirPatientsRequest.new(
  connection_id: '<id>'
)
res = s.patient.list_fhir_patients(request: req)

unless res.fhir_bundle.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [Models::Operations::ListFhirPatientsRequest](../../models/operations/listfhirpatientsrequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[T.nilable(Models::Operations::ListFhirPatientsResponse)](../../models/operations/listfhirpatientsresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_healthcare_patients

Returns a list of HealthcarePatients. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listHealthcarePatients" method="get" path="/healthcare/{connection_id}/patient" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListHealthcarePatientsRequest.new(
  connection_id: '<id>'
)
res = s.patient.list_healthcare_patients(request: req)

unless res.healthcare_patients.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                     | Type                                                                                                          | Required                                                                                                      | Description                                                                                                   |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                     | [Models::Operations::ListHealthcarePatientsRequest](../../models/operations/listhealthcarepatientsrequest.md) | :heavy_check_mark:                                                                                            | The request object to use for the request.                                                                    |

### Response

**[T.nilable(Models::Operations::ListHealthcarePatientsResponse)](../../models/operations/listhealthcarepatientsresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_healthcare_patient

Updates the HealthcarePatient identified by `id`. Provide the unified HealthcarePatient fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchHealthcarePatient" method="patch" path="/healthcare/{connection_id}/patient/{id}" example="healthcare_patient" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchHealthcarePatientRequest.new(
  healthcare_patient: Models::Shared::HealthcarePatient.new(
    address: Models::Shared::PropertyHealthcarePatientAddress.new(
      address1: '3645 Leonardo Place',
      city: 'Estelleland',
      country: 'US',
      postal_code: '99263-6004',
      region: 'New Jersey'
    ),
    birthdate: '1942-01-20',
    contacts: [
      Models::Shared::HealthcarePatientContact.new(
        emails: [],
        name: 'Ambrose Welch',
        relationship: 'Spouse',
        telephones: [
          Models::Shared::HealthcareTelephone.new(
            telephone: '323.524.3947 x89014',
            type: Models::Shared::HealthcareTelephoneType::MOBILE
          ),
        ]
      ),
    ],
    created_at: DateTime.iso8601('2021-06-05T21:08:04.917Z'),
    emails: [
      Models::Shared::HealthcareEmail.new(
        email: 'monroe.bauch@icloud.com',
        type: Models::Shared::HealthcareEmailType::HOME
      ),
    ],
    first_name: 'Monroe',
    gender: Models::Shared::HealthcarePatientGender::FEMALE,
    id: '6fb16e48-9cda-4186-8cbe-dc71f1fba39d',
    identifiers: [
      Models::Shared::HealthcareIdentifier.new(
        type: Models::Shared::HealthcareIdentifierType::MRN,
        value: '51559512'
      ),
    ],
    is_active: true,
    is_deceased: false,
    language: 'zh',
    last_name: 'Bauch',
    metadata: [],
    name: 'Monroe Bauch',
    practitioner_ids: [],
    telephones: [
      Models::Shared::HealthcareTelephone.new(
        telephone: '1-555-902-3082 x9590',
        type: Models::Shared::HealthcareTelephoneType::MOBILE
      ),
    ],
    updated_at: DateTime.iso8601('2026-08-19T22:32:03.731Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.patient.patch_healthcare_patient(request: req)

unless res.healthcare_patient.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                     | Type                                                                                                          | Required                                                                                                      | Description                                                                                                   |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                     | [Models::Operations::PatchHealthcarePatientRequest](../../models/operations/patchhealthcarepatientrequest.md) | :heavy_check_mark:                                                                                            | The request object to use for the request.                                                                    |

### Response

**[T.nilable(Models::Operations::PatchHealthcarePatientResponse)](../../models/operations/patchhealthcarepatientresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_healthcare_patient

Updates the HealthcarePatient identified by `id`. Provide the unified HealthcarePatient fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateHealthcarePatient" method="put" path="/healthcare/{connection_id}/patient/{id}" example="healthcare_patient" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdateHealthcarePatientRequest.new(
  healthcare_patient: Models::Shared::HealthcarePatient.new(
    address: Models::Shared::PropertyHealthcarePatientAddress.new(
      address1: '3645 Leonardo Place',
      city: 'Estelleland',
      country: 'US',
      postal_code: '99263-6004',
      region: 'New Jersey'
    ),
    birthdate: '1942-01-20',
    contacts: [
      Models::Shared::HealthcarePatientContact.new(
        emails: [],
        name: 'Ambrose Welch',
        relationship: 'Spouse',
        telephones: [
          Models::Shared::HealthcareTelephone.new(
            telephone: '323.524.3947 x89014',
            type: Models::Shared::HealthcareTelephoneType::MOBILE
          ),
        ]
      ),
    ],
    created_at: DateTime.iso8601('2021-06-05T21:08:04.917Z'),
    emails: [
      Models::Shared::HealthcareEmail.new(
        email: 'monroe.bauch@icloud.com',
        type: Models::Shared::HealthcareEmailType::HOME
      ),
    ],
    first_name: 'Monroe',
    gender: Models::Shared::HealthcarePatientGender::FEMALE,
    id: '6fb16e48-9cda-4186-8cbe-dc71f1fba39d',
    identifiers: [
      Models::Shared::HealthcareIdentifier.new(
        type: Models::Shared::HealthcareIdentifierType::MRN,
        value: '51559512'
      ),
    ],
    is_active: true,
    is_deceased: false,
    language: 'zh',
    last_name: 'Bauch',
    metadata: [],
    name: 'Monroe Bauch',
    practitioner_ids: [],
    telephones: [
      Models::Shared::HealthcareTelephone.new(
        telephone: '1-555-902-3082 x9590',
        type: Models::Shared::HealthcareTelephoneType::MOBILE
      ),
    ],
    updated_at: DateTime.iso8601('2026-08-19T22:32:03.731Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.patient.update_healthcare_patient(request: req)

unless res.healthcare_patient.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                       | Type                                                                                                            | Required                                                                                                        | Description                                                                                                     |
| --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                       | [Models::Operations::UpdateHealthcarePatientRequest](../../models/operations/updatehealthcarepatientrequest.md) | :heavy_check_mark:                                                                                              | The request object to use for the request.                                                                      |

### Response

**[T.nilable(Models::Operations::UpdateHealthcarePatientResponse)](../../models/operations/updatehealthcarepatientresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |