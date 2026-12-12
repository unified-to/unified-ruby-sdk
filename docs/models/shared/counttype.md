# CountType

ONE: one conversion per click; EVERY: every conversion after a click

## Example Usage

```ruby
require "unified_ruby_sdk"

value = CountType::ONE

# Open enum: use .deserialize() to create instances from custom string values
custom = CountType.deserialize("custom_value")
```


## Values

| Name    | Value   |
| ------- | ------- |
| `ONE`   | ONE     |
| `EVERY` | EVERY   |