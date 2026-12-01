# Method

the payment method

## Example Usage

```ruby
require "unified_ruby_sdk"

value = Method::ACH

# Open enum: use .deserialize() to create instances from custom string values
custom = Method.deserialize("custom_value")
```


## Values

| Name          | Value         |
| ------------- | ------------- |
| `ACH`         | ACH           |
| `CREDIT_CARD` | CREDIT_CARD   |
| `DEBIT_CARD`  | DEBIT_CARD    |
| `CHECK`       | CHECK         |
| `CASH`        | CASH          |
| `MONEY_ORDER` | MONEY_ORDER   |
| `OTHER`       | OTHER         |