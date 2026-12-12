# AdsConversioneventCategory

What happened (purchase, lead, ...); integrations map it to the platform's standard event (e.g. Meta Purchase)

## Example Usage

```ruby
require "unified_ruby_sdk"

value = AdsConversioneventCategory::PURCHASE

# Open enum: use .deserialize() to create instances from custom string values
custom = AdsConversioneventCategory.deserialize("custom_value")
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `PURCHASE`         | PURCHASE           |
| `LEAD`             | LEAD               |
| `SIGNUP`           | SIGNUP             |
| `ADD_TO_CART`      | ADD_TO_CART        |
| `BEGIN_CHECKOUT`   | BEGIN_CHECKOUT     |
| `PAGE_VIEW`        | PAGE_VIEW          |
| `DOWNLOAD`         | DOWNLOAD           |
| `SUBSCRIBE`        | SUBSCRIBE          |
| `CONTACT`          | CONTACT            |
| `BOOK_APPOINTMENT` | BOOK_APPOINTMENT   |
| `PHONE_CALL`       | PHONE_CALL         |
| `OTHER`            | OTHER              |