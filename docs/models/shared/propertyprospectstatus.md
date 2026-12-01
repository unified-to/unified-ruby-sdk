# PropertyProspectStatus

the prospect status in the leasing pipeline

## Example Usage

```ruby
require "unified_ruby_sdk"

value = PropertyProspectStatus::NEW

# Open enum: use .deserialize() to create instances from custom string values
custom = PropertyProspectStatus.deserialize("custom_value")
```


## Values

| Name             | Value            |
| ---------------- | ---------------- |
| `NEW`            | NEW              |
| `CONTACTED`      | CONTACTED        |
| `TOUR_SCHEDULED` | TOUR_SCHEDULED   |
| `TOURED`         | TOURED           |
| `APPLIED`        | APPLIED          |
| `APPROVED`       | APPROVED         |
| `LEASED`         | LEASED           |
| `LOST`           | LOST             |
| `OTHER`          | OTHER            |