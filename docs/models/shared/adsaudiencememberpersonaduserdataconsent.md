# AdsAudiencememberPersonAdUserDataConsent

Whether the person agreed to their data being sent to the platform for advertising (EU DMA consent); unset = not specified

## Example Usage

```ruby
require "unified_ruby_sdk"

value = AdsAudiencememberPersonAdUserDataConsent::GRANTED

# Open enum: use .deserialize() to create instances from custom string values
custom = AdsAudiencememberPersonAdUserDataConsent.deserialize("custom_value")
```


## Values

| Name      | Value     |
| --------- | --------- |
| `GRANTED` | GRANTED   |
| `DENIED`  | DENIED    |