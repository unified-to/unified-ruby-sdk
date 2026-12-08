# Platform

The social network the post is published on

## Example Usage

```ruby
require "unified_ruby_sdk"

value = Platform::BLUESKY

# Open enum: use .deserialize() to create instances from custom string values
custom = Platform.deserialize("custom_value")
```


## Values

| Name              | Value             |
| ----------------- | ----------------- |
| `BLUESKY`         | BLUESKY           |
| `FACEBOOK`        | FACEBOOK          |
| `GOOGLE_BUSINESS` | GOOGLE_BUSINESS   |
| `INSTAGRAM`       | INSTAGRAM         |
| `LINKEDIN`        | LINKEDIN          |
| `MASTODON`        | MASTODON          |
| `PINTEREST`       | PINTEREST         |
| `REDDIT`          | REDDIT            |
| `SNAPCHAT`        | SNAPCHAT          |
| `TELEGRAM`        | TELEGRAM          |
| `THREADS`         | THREADS           |
| `TIKTOK`          | TIKTOK            |
| `TUMBLR`          | TUMBLR            |
| `TWITTER`         | TWITTER           |
| `YOUTUBE`         | YOUTUBE           |
| `OTHER`           | OTHER             |