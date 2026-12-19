# Decision

## Overview

### Available Operations

* [create_genai_decision](#create_genai_decision) - Create a decision

## create_genai_decision

Creates a GenaiDecision. Provide the unified GenaiDecision fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created GenaiDecision.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createGenaiDecision" method="post" path="/genai/{connection_id}/decision" example="genai_decision" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.decision.create_genai_decision(genai_decision: Models::Shared::GenaiDecision.new(
  answers: [
    Models::Shared::GenaiAnswer.new(
      confidence: 0.7_631_093_072_704_971,
      id: 'o0ysSc4S',
      probabilities: [
        Models::Shared::GenaiAnswerProbability.new(
          option: 'qui',
          probability: 0.1_041_784_395_929_426
        ),
        Models::Shared::GenaiAnswerProbability.new(
          option: 'advenio',
          probability: 0.020_018_219_016_492_367
        ),
      ],
      score: 0.19_052_154_896_780_849,
      type: Models::Shared::GenaiAnswerType::SCORE,
      value: 'conor'
    ),
    Models::Shared::GenaiAnswer.new(
      confidence: 0.8_946_057_627_908_885,
      id: 'clBft6dQ',
      probabilities: [
        Models::Shared::GenaiAnswerProbability.new(
          option: 'comitatus',
          probability: 0.7_115_685_022_436_082
        ),
      ],
      score: 0.9_313_188_439_700_752,
      type: Models::Shared::GenaiAnswerType::CHOICE,
      value: 'spoliatio'
    ),
  ],
  messages: [
    Models::Shared::GenaiContent.new(
      content: 'Aequitas voluptas carpo perferendis voluptates tamisium expedita urbanus.',
      images: [],
      role: Models::Shared::Role::USER
    ),
    Models::Shared::GenaiContent.new(
      content: 'Summisse temptatio vicissitudo alius patria tot perspiciatis triduana agnitio.',
      images: [],
      role: Models::Shared::Role::SYSTEM
    ),
  ],
  questions: [
    Models::Shared::GenaiQuestion.new(
      id: 'x3Rd3fyG',
      instructions: 'Suggero dedico sumo theatrum conitor tres aestivus defendo damnatio terminatio.',
      options: [
        'vulgo',
        'caterva',
      ],
      type: Models::Shared::GenaiQuestionType::BOOLEAN
    ),
    Models::Shared::GenaiQuestion.new(
      id: 'MXDj653v',
      instructions: 'Voluptatem centum unde cervus defessus allatus amitto summisse.',
      options: [
        'vita',
        'sursum',
      ],
      type: Models::Shared::GenaiQuestionType::BOOLEAN
    ),
  ],
  tokens_used: 325.0
), connection_id: '<id>')

unless res.genai_decision.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `genai_decision`                                                                                                                                 | [Models::Shared::GenaiDecision](../../models/shared/genaidecision.md)                                                                            | :heavy_check_mark:                                                                                                                               | N/A                                                                                                                                              |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreateGenaiDecisionQueryParamFields](../../models/operations/creategenaidecisionqueryparamfields.md)>              | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreateGenaiDecisionResponse)](../../models/operations/creategenaidecisionresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |