# FhirCoverageStatus

active | cancelled | draft | entered-in-error

## Example Usage

```ruby
require "unified_ruby_sdk"

value = FhirCoverageStatus::ACTIVE

# Open enum: use .deserialize() to create instances from custom string values
custom = FhirCoverageStatus.deserialize("custom_value")
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `ACTIVE`           | active             |
| `CANCELLED`        | cancelled          |
| `DRAFT`            | draft              |
| `ENTERED_IN_ERROR` | entered-in-error   |