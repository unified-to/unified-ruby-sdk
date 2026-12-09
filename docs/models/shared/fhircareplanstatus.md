# FhirCarePlanStatus

draft | active | on-hold | revoked | completed | entered-in-error | unknown

## Example Usage

```ruby
require "unified_ruby_sdk"

value = FhirCarePlanStatus::DRAFT

# Open enum: use .deserialize() to create instances from custom string values
custom = FhirCarePlanStatus.deserialize("custom_value")
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `DRAFT`            | draft              |
| `ACTIVE`           | active             |
| `ON_HOLD`          | on-hold            |
| `REVOKED`          | revoked            |
| `COMPLETED`        | completed          |
| `ENTERED_IN_ERROR` | entered-in-error   |
| `UNKNOWN`          | unknown            |