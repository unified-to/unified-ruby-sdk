# PropertyWorkorderStatus

the work order status

## Example Usage

```ruby
require "unified_ruby_sdk"

value = PropertyWorkorderStatus::OPEN

# Open enum: use .deserialize() to create instances from custom string values
custom = PropertyWorkorderStatus.deserialize("custom_value")
```


## Values

| Name          | Value         |
| ------------- | ------------- |
| `OPEN`        | OPEN          |
| `IN_PROGRESS` | IN_PROGRESS   |
| `ON_HOLD`     | ON_HOLD       |
| `COMPLETED`   | COMPLETED     |
| `CANCELLED`   | CANCELLED     |
| `OTHER`       | OTHER         |