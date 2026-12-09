# FhirCarePlanResourceType

Always CarePlan

## Example Usage

```ruby
require "unified_ruby_sdk"

value = FhirCarePlanResourceType::PATIENT

# Open enum: use .deserialize() to create instances from custom string values
custom = FhirCarePlanResourceType.deserialize("custom_value")
```


## Values

| Name                   | Value                  |
| ---------------------- | ---------------------- |
| `PATIENT`              | Patient                |
| `PRACTITIONER`         | Practitioner           |
| `ENCOUNTER`            | Encounter              |
| `OBSERVATION`          | Observation            |
| `CONDITION`            | Condition              |
| `ALLERGY_INTOLERANCE`  | AllergyIntolerance     |
| `MEDICATION_REQUEST`   | MedicationRequest      |
| `IMMUNIZATION`         | Immunization           |
| `BUNDLE`               | Bundle                 |
| `OPERATION_OUTCOME`    | OperationOutcome       |
| `CAPABILITY_STATEMENT` | CapabilityStatement    |
| `DIAGNOSTIC_REPORT`    | DiagnosticReport       |
| `DOCUMENT_REFERENCE`   | DocumentReference      |
| `PROCEDURE`            | Procedure              |
| `CARE_PLAN`            | CarePlan               |
| `GOAL`                 | Goal                   |
| `COVERAGE`             | Coverage               |
| `APPOINTMENT`          | Appointment            |
| `LOCATION`             | Location               |