# Priority

the work order priority

## Example Usage

```ruby
require "unified_ruby_sdk"

value = Priority::LOW

# Open enum: use .deserialize() to create instances from custom string values
custom = Priority.deserialize("custom_value")
```


## Values

| Name        | Value       |
| ----------- | ----------- |
| `LOW`       | LOW         |
| `MEDIUM`    | MEDIUM      |
| `HIGH`      | HIGH        |
| `EMERGENCY` | EMERGENCY   |