# AdsConversioneventType

CONVERSION uploads a new conversion; RETRACTION / RESTATEMENT adjust an earlier one

## Example Usage

```ruby
require "unified_ruby_sdk"

value = AdsConversioneventType::CONVERSION

# Open enum: use .deserialize() to create instances from custom string values
custom = AdsConversioneventType.deserialize("custom_value")
```


## Values

| Name          | Value         |
| ------------- | ------------- |
| `CONVERSION`  | CONVERSION    |
| `RETRACTION`  | RETRACTION    |
| `RESTATEMENT` | RESTATEMENT   |