# FhirProcedureStatus

preparation | in-progress | not-done | on-hold | stopped | completed | entered-in-error | unknown

## Example Usage

```ruby
require "unified_ruby_sdk"

value = FhirProcedureStatus::PREPARATION

# Open enum: use .deserialize() to create instances from custom string values
custom = FhirProcedureStatus.deserialize("custom_value")
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `PREPARATION`      | preparation        |
| `IN_PROGRESS`      | in-progress        |
| `NOT_DONE`         | not-done           |
| `ON_HOLD`          | on-hold            |
| `STOPPED`          | stopped            |
| `COMPLETED`        | completed          |
| `ENTERED_IN_ERROR` | entered-in-error   |
| `UNKNOWN`          | unknown            |