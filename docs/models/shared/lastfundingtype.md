# LastFundingType

The type of the company's latest funding round

## Example Usage

```ruby
require "unified_ruby_sdk"

value = LastFundingType::PRE_SEED

# Open enum: use .deserialize() to create instances from custom string values
custom = LastFundingType.deserialize("custom_value")
```


## Values

| Name             | Value            |
| ---------------- | ---------------- |
| `PRE_SEED`       | PRE_SEED         |
| `SEED`           | SEED             |
| `SERIES_A`       | SERIES_A         |
| `SERIES_B`       | SERIES_B         |
| `SERIES_C`       | SERIES_C         |
| `SERIES_D`       | SERIES_D         |
| `SERIES_E_PLUS`  | SERIES_E_PLUS    |
| `DEBT`           | DEBT             |
| `GRANT`          | GRANT            |
| `PRIVATE_EQUITY` | PRIVATE_EQUITY   |
| `OTHER`          | OTHER            |