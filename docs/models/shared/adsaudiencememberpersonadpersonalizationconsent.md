# AdsAudiencememberPersonAdPersonalizationConsent

Whether the person agreed to personalized advertising (EU DMA consent); unset = not specified

## Example Usage

```ruby
require "unified_ruby_sdk"

value = AdsAudiencememberPersonAdPersonalizationConsent::GRANTED

# Open enum: use .deserialize() to create instances from custom string values
custom = AdsAudiencememberPersonAdPersonalizationConsent.deserialize("custom_value")
```


## Values

| Name      | Value     |
| --------- | --------- |
| `GRANTED` | GRANTED   |
| `DENIED`  | DENIED    |