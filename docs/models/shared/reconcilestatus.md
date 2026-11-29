# ReconcileStatus

Bank reconciliation state of the transaction

## Example Usage

```ruby
require "unified_ruby_sdk"

value = ReconcileStatus::UNRECONCILED

# Open enum: use .deserialize() to create instances from custom string values
custom = ReconcileStatus.deserialize("custom_value")
```


## Values

| Name           | Value          |
| -------------- | -------------- |
| `UNRECONCILED` | UNRECONCILED   |
| `CLEARED`      | CLEARED        |
| `RECONCILED`   | RECONCILED     |