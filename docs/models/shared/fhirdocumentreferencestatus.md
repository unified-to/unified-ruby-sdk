# FhirDocumentReferenceStatus

current | superseded | entered-in-error

## Example Usage

```ruby
require "unified_ruby_sdk"

value = FhirDocumentReferenceStatus::CURRENT

# Open enum: use .deserialize() to create instances from custom string values
custom = FhirDocumentReferenceStatus.deserialize("custom_value")
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `CURRENT`          | current            |
| `SUPERSEDED`       | superseded         |
| `ENTERED_IN_ERROR` | entered-in-error   |