# AffiliateConversionStatus

## Example Usage

```ruby
require "unified_ruby_sdk"

value = AffiliateConversionStatus::PENDING

# Open enum: use .deserialize() to create instances from custom string values
custom = AffiliateConversionStatus.deserialize("custom_value")
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `PENDING`  | PENDING    |
| `APPROVED` | APPROVED   |
| `PAID`     | PAID       |
| `REJECTED` | REJECTED   |
| `OTHER`    | OTHER      |