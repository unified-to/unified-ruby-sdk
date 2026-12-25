# Audiencemember

## Overview

### Available Operations

* [create_ads_audiencemember](#create_ads_audiencemember) - Create an audiencemember

## create_ads_audiencemember

Creates a AdsAudiencemember. Provide the unified AdsAudiencemember fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsAudiencemember.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createAdsAudiencemember" method="post" path="/ads/{connection_id}/audiencemember" example="ads_audiencemember" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.audiencemember.create_ads_audiencemember(ads_audiencemember: Models::Shared::AdsAudiencemember.new(
  action: Models::Shared::Action::ADD,
  created_at: DateTime.iso8601('2021-05-06T13:32:24.653Z'),
  id: '87407730-9a1f-4628-b584-ced4c3d1d456',
  is_hashed: false,
  member_count: 4.0,
  members: [
    Models::Shared::AdsAudiencememberPerson.new(
      ad_personalization_consent: Models::Shared::AdsAudiencememberPersonAdPersonalizationConsent::GRANTED,
      ad_user_data_consent: Models::Shared::AdsAudiencememberPersonAdUserDataConsent::GRANTED,
      company_name: 'Crist, Moen and Shanahan',
      country: 'US',
      emails: [
        'Dolly.Johnson30@gmail.com',
      ],
      first_name: 'Amber',
      job_title: 'Chief Assurance Administrator',
      last_name: 'O\'Reilly',
      postal_code: '92677'
    ),
    Models::Shared::AdsAudiencememberPerson.new(
      ad_personalization_consent: Models::Shared::AdsAudiencememberPersonAdPersonalizationConsent::GRANTED,
      ad_user_data_consent: Models::Shared::AdsAudiencememberPersonAdUserDataConsent::GRANTED,
      country: 'US',
      emails: [
        'Isabell.Rowe@gmail.com',
      ],
      first_name: 'Antoinette',
      job_title: 'Senior Mobility Officer',
      last_name: 'Grady',
      postal_code: '59733'
    ),
    Models::Shared::AdsAudiencememberPerson.new(
      ad_personalization_consent: Models::Shared::AdsAudiencememberPersonAdPersonalizationConsent::GRANTED,
      ad_user_data_consent: Models::Shared::AdsAudiencememberPersonAdUserDataConsent::GRANTED,
      company_name: 'Considine, Hyatt and D\'Amore',
      country: 'US',
      emails: [
        'Fannie_Veum@hotmail.com',
      ],
      first_name: 'Nayeli',
      last_name: 'Hoeger',
      postal_code: '86782'
    ),
    Models::Shared::AdsAudiencememberPerson.new(
      ad_personalization_consent: Models::Shared::AdsAudiencememberPersonAdPersonalizationConsent::GRANTED,
      ad_user_data_consent: Models::Shared::AdsAudiencememberPersonAdUserDataConsent::GRANTED,
      country: 'US',
      emails: [
        'Zelma_Wunsch@gmail.com',
      ],
      first_name: 'Gloria',
      last_name: 'Bins',
      postal_code: '23737'
    ),
  ],
  metadata: [],
  updated_at: DateTime.iso8601('2025-07-10T16:48:43.121Z')
), connection_id: '<id>')

unless res.ads_audiencemember.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ads_audiencemember`                                                                                                                             | [Models::Shared::AdsAudiencemember](../../models/shared/adsaudiencemember.md)                                                                    | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreateAdsAudiencememberQueryParamFields](../../models/operations/createadsaudiencememberqueryparamfields.md)>      | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreateAdsAudiencememberResponse)](../../models/operations/createadsaudiencememberresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |