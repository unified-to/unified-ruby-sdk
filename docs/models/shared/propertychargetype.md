# PropertyChargeType

the normalized charge type

## Example Usage

```ruby
require "unified_ruby_sdk"

value = PropertyChargeType::RENT

# Open enum: use .deserialize() to create instances from custom string values
custom = PropertyChargeType.deserialize("custom_value")
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `RENT`     | RENT       |
| `DEPOSIT`  | DEPOSIT    |
| `FEE`      | FEE        |
| `LATE_FEE` | LATE_FEE   |
| `UTILITY`  | UTILITY    |
| `CREDIT`   | CREDIT     |
| `OTHER`    | OTHER      |