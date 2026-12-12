# AdsConversionType

How conversions are recorded (website tag, app, phone call, offline upload, import)

## Example Usage

```ruby
require "unified_ruby_sdk"

value = AdsConversionType::WEBSITE

# Open enum: use .deserialize() to create instances from custom string values
custom = AdsConversionType.deserialize("custom_value")
```


## Values

| Name             | Value            |
| ---------------- | ---------------- |
| `WEBSITE`        | WEBSITE          |
| `APP`            | APP              |
| `PHONE_CALL`     | PHONE_CALL       |
| `OFFLINE_UPLOAD` | OFFLINE_UPLOAD   |
| `IMPORT`         | IMPORT           |
| `OTHER`          | OTHER            |