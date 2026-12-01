# PropertyPaymentStatus

the payment status

## Example Usage

```ruby
require "unified_ruby_sdk"

value = PropertyPaymentStatus::PENDING

# Open enum: use .deserialize() to create instances from custom string values
custom = PropertyPaymentStatus.deserialize("custom_value")
```


## Values

| Name        | Value       |
| ----------- | ----------- |
| `PENDING`   | PENDING     |
| `COMPLETED` | COMPLETED   |
| `FAILED`    | FAILED      |
| `REVERSED`  | REVERSED    |
| `OTHER`     | OTHER       |