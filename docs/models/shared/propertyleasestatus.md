# PropertyLeaseStatus

the lease status

## Example Usage

```ruby
require "unified_ruby_sdk"

value = PropertyLeaseStatus::PENDING

# Open enum: use .deserialize() to create instances from custom string values
custom = PropertyLeaseStatus.deserialize("custom_value")
```


## Values

| Name         | Value        |
| ------------ | ------------ |
| `PENDING`    | PENDING      |
| `FUTURE`     | FUTURE       |
| `ACTIVE`     | ACTIVE       |
| `NOTICE`     | NOTICE       |
| `EXPIRED`    | EXPIRED      |
| `TERMINATED` | TERMINATED   |
| `CANCELLED`  | CANCELLED    |
| `OTHER`      | OTHER        |