# FhirAppointmentStatus

proposed | pending | booked | arrived | fulfilled | cancelled | noshow | entered-in-error | checked-in | waitlist

## Example Usage

```ruby
require "unified_ruby_sdk"

value = FhirAppointmentStatus::PROPOSED

# Open enum: use .deserialize() to create instances from custom string values
custom = FhirAppointmentStatus.deserialize("custom_value")
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `PROPOSED`         | proposed           |
| `PENDING`          | pending            |
| `BOOKED`           | booked             |
| `ARRIVED`          | arrived            |
| `FULFILLED`        | fulfilled          |
| `CANCELLED`        | cancelled          |
| `NOSHOW`           | noshow             |
| `ENTERED_IN_ERROR` | entered-in-error   |
| `CHECKED_IN`       | checked-in         |
| `WAITLIST`         | waitlist           |