# MatchType

## Example Usage

```ruby
require "unified_ruby_sdk"

value = MatchType::CONTAINS

# Open enum: use .deserialize() to create instances from custom string values
custom = MatchType.deserialize("custom_value")
```


## Values

| Name          | Value         |
| ------------- | ------------- |
| `CONTAINS`    | CONTAINS      |
| `EQUALS`      | EQUALS        |
| `STARTS_WITH` | STARTS_WITH   |