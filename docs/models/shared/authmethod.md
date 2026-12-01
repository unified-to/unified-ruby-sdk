# AuthMethod

How the call was authenticated

## Example Usage

```ruby
require "unified_ruby_sdk"

value = AuthMethod::SESSION

# Open enum: use .deserialize() to create instances from custom string values
custom = AuthMethod.deserialize("custom_value")
```


## Values

| Name                   | Value                  |
| ---------------------- | ---------------------- |
| `SESSION`              | session                |
| `ENTERPRISE_MANAGED`   | enterprise_managed     |
| `SERVICE_KEY`          | service_key            |
| `API_KEY`              | api_key                |
| `LEGACY_API_KEY`       | legacy_api_key         |
| `MCP_CONNECTION_TOKEN` | mcp_connection_token   |