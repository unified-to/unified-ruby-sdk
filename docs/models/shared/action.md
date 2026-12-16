# Action

ADD or REMOVE, for every person in this upload

## Example Usage

```ruby
require "unified_ruby_sdk"

value = Action::ADD

# Open enum: use .deserialize() to create instances from custom string values
custom = Action.deserialize("custom_value")
```


## Values

| Name     | Value    |
| -------- | -------- |
| `ADD`    | ADD      |
| `REMOVE` | REMOVE   |