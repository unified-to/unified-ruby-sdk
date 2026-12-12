# PropertyAdsReportMetricsAdApprovalStatus

read-only; provider policy review outcome

## Example Usage

```ruby
require "unified_ruby_sdk"

value = PropertyAdsReportMetricsAdApprovalStatus::APPROVED

# Open enum: use .deserialize() to create instances from custom string values
custom = PropertyAdsReportMetricsAdApprovalStatus.deserialize("custom_value")
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `APPROVED`         | APPROVED           |
| `APPROVED_LIMITED` | APPROVED_LIMITED   |
| `DISAPPROVED`      | DISAPPROVED        |
| `UNDER_REVIEW`     | UNDER_REVIEW       |