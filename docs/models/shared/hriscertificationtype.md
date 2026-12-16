# HrisCertificationType

whether this is a certification or a professional license

## Example Usage

```ruby
require "unified_ruby_sdk"

value = HrisCertificationType::CERTIFICATION

# Open enum: use .deserialize() to create instances from custom string values
custom = HrisCertificationType.deserialize("custom_value")
```


## Values

| Name            | Value           |
| --------------- | --------------- |
| `CERTIFICATION` | CERTIFICATION   |
| `LICENSE`       | LICENSE         |
| `OTHER`         | OTHER           |