# DocStatus

preliminary | final (preliminary: an unsigned draft awaiting sign-off)

## Example Usage

```ruby
require "unified_ruby_sdk"

value = DocStatus::PRELIMINARY

# Open enum: use .deserialize() to create instances from custom string values
custom = DocStatus.deserialize("custom_value")
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `PRELIMINARY`      | preliminary        |
| `FINAL`            | final              |
| `AMENDED`          | amended            |
| `ENTERED_IN_ERROR` | entered-in-error   |