# Source

Where the conversion happened (Meta action_source)

## Example Usage

```ruby
require "unified_ruby_sdk"

value = Source::WEBSITE

# Open enum: use .deserialize() to create instances from custom string values
custom = Source.deserialize("custom_value")
```


## Values

| Name                 | Value                |
| -------------------- | -------------------- |
| `WEBSITE`            | WEBSITE              |
| `APP`                | APP                  |
| `EMAIL`              | EMAIL                |
| `PHONE_CALL`         | PHONE_CALL           |
| `CHAT`               | CHAT                 |
| `PHYSICAL_STORE`     | PHYSICAL_STORE       |
| `BUSINESS_MESSAGING` | BUSINESS_MESSAGING   |
| `SYSTEM_GENERATED`   | SYSTEM_GENERATED     |
| `OTHER`              | OTHER                |