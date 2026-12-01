# PropertyUnitStatus

the occupancy status of the unit

## Example Usage

```ruby
require "unified_ruby_sdk"

value = PropertyUnitStatus::VACANT

# Open enum: use .deserialize() to create instances from custom string values
custom = PropertyUnitStatus.deserialize("custom_value")
```


## Values

| Name          | Value         |
| ------------- | ------------- |
| `VACANT`      | VACANT        |
| `OCCUPIED`    | OCCUPIED      |
| `NOTICE`      | NOTICE        |
| `UNAVAILABLE` | UNAVAILABLE   |
| `OTHER`       | OTHER         |