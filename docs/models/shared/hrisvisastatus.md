# HrisVisaStatus

## Example Usage

```ruby
require "unified_ruby_sdk"

value = HrisVisaStatus::ACTIVE

# Open enum: use .deserialize() to create instances from custom string values
custom = HrisVisaStatus.deserialize("custom_value")
```


## Values

| Name      | Value     |
| --------- | --------- |
| `ACTIVE`  | ACTIVE    |
| `EXPIRED` | EXPIRED   |
| `PENDING` | PENDING   |
| `REVOKED` | REVOKED   |