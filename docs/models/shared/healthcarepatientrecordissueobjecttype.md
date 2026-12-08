# HealthcarePatientRecordIssueObjectType

The object type the issue is about

## Example Usage

```ruby
require "unified_ruby_sdk"

value = HealthcarePatientRecordIssueObjectType::ENCOUNTER

# Open enum: use .deserialize() to create instances from custom string values
custom = HealthcarePatientRecordIssueObjectType.deserialize("custom_value")
```


## Values

| Name           | Value          |
| -------------- | -------------- |
| `ENCOUNTER`    | ENCOUNTER      |
| `CONDITION`    | CONDITION      |
| `ALLERGY`      | ALLERGY        |
| `MEDICATION`   | MEDICATION     |
| `OBSERVATION`  | OBSERVATION    |
| `IMMUNIZATION` | IMMUNIZATION   |
| `DOCUMENT`     | DOCUMENT       |
| `PROCEDURE`    | PROCEDURE      |
| `REPORT`       | REPORT         |
| `CAREPLAN`     | CAREPLAN       |
| `GOAL`         | GOAL           |
| `COVERAGE`     | COVERAGE       |
| `APPOINTMENT`  | APPOINTMENT    |