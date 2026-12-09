# LifecycleStatus

proposed | planned | accepted | active | on-hold | completed | cancelled | entered-in-error | rejected

## Example Usage

```ruby
require "unified_ruby_sdk"

value = LifecycleStatus::PROPOSED

# Open enum: use .deserialize() to create instances from custom string values
custom = LifecycleStatus.deserialize("custom_value")
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `PROPOSED`         | proposed           |
| `PLANNED`          | planned            |
| `ACCEPTED`         | accepted           |
| `ACTIVE`           | active             |
| `ON_HOLD`          | on-hold            |
| `COMPLETED`        | completed          |
| `CANCELLED`        | cancelled          |
| `ENTERED_IN_ERROR` | entered-in-error   |
| `REJECTED`         | rejected           |