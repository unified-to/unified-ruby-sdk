# Unit

## Example Usage

```ruby
require "unified_ruby_sdk"

value = Unit::PER_HOUR

# Open enum: use .deserialize() to create instances from custom string values
custom = Unit.deserialize("custom_value")
```


## Values

| Name        | Value       |
| ----------- | ----------- |
| `PER_HOUR`  | PER_HOUR    |
| `PER_DAY`   | PER_DAY     |
| `PER_WEEK`  | PER_WEEK    |
| `PER_MONTH` | PER_MONTH   |
| `PER_YEAR`  | PER_YEAR    |
| `PER_NIGHT` | PER_NIGHT   |