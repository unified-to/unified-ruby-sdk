# Dms

## Overview

### Available Operations

* [create_dms_appointment](#create_dms_appointment) - Create an appointment
* [create_dms_opcode](#create_dms_opcode) - Create an opcode
* [create_dms_part](#create_dms_part) - Create a part
* [create_dms_partsale](#create_dms_partsale) - Create a partsale
* [create_dms_repairorder](#create_dms_repairorder) - Create a repairorder
* [create_dms_vehicle](#create_dms_vehicle) - Create a vehicle
* [create_dms_vehiclesale](#create_dms_vehiclesale) - Create a vehiclesale
* [get_dms_appointment](#get_dms_appointment) - Retrieve an appointment
* [get_dms_opcode](#get_dms_opcode) - Retrieve an opcode
* [get_dms_part](#get_dms_part) - Retrieve a part
* [get_dms_partsale](#get_dms_partsale) - Retrieve a partsale
* [get_dms_repairorder](#get_dms_repairorder) - Retrieve a repairorder
* [get_dms_vehicle](#get_dms_vehicle) - Retrieve a vehicle
* [get_dms_vehiclesale](#get_dms_vehiclesale) - Retrieve a vehiclesale
* [list_dms_appointments](#list_dms_appointments) - List all appointments
* [list_dms_opcodes](#list_dms_opcodes) - List all opcodes
* [list_dms_parts](#list_dms_parts) - List all parts
* [list_dms_partsales](#list_dms_partsales) - List all partsales
* [list_dms_repairorders](#list_dms_repairorders) - List all repairorders
* [list_dms_vehicles](#list_dms_vehicles) - List all vehicles
* [list_dms_vehiclesales](#list_dms_vehiclesales) - List all vehiclesales
* [patch_dms_appointment](#patch_dms_appointment) - Update an appointment
* [patch_dms_opcode](#patch_dms_opcode) - Update an opcode
* [patch_dms_part](#patch_dms_part) - Update a part
* [patch_dms_partsale](#patch_dms_partsale) - Update a partsale
* [patch_dms_repairorder](#patch_dms_repairorder) - Update a repairorder
* [patch_dms_vehicle](#patch_dms_vehicle) - Update a vehicle
* [patch_dms_vehiclesale](#patch_dms_vehiclesale) - Update a vehiclesale
* [remove_dms_appointment](#remove_dms_appointment) - Remove an appointment
* [update_dms_appointment](#update_dms_appointment) - Update an appointment
* [update_dms_opcode](#update_dms_opcode) - Update an opcode
* [update_dms_part](#update_dms_part) - Update a part
* [update_dms_partsale](#update_dms_partsale) - Update a partsale
* [update_dms_repairorder](#update_dms_repairorder) - Update a repairorder
* [update_dms_vehicle](#update_dms_vehicle) - Update a vehicle
* [update_dms_vehiclesale](#update_dms_vehiclesale) - Update a vehiclesale

## create_dms_appointment

Creates a DmsAppointment. Provide the unified DmsAppointment fields in the request body; they are mapped to the provider's API. Returns the created DmsAppointment.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createDmsAppointment" method="post" path="/dms/{connection_id}/appointment" example="dms_appointment" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.dms.create_dms_appointment(dms_appointment: Models::Shared::DmsAppointment.new(
  created_at: DateTime.iso8601('2023-10-16T02:56:45.127Z'),
  end_at: DateTime.iso8601('2026-05-24T11:53:05.286Z'),
  id: '11af471e-5c41-466e-b4d1-d999fa31dce7',
  metadata: [],
  notes: 'Soluta conitor timidus confero.',
  number: 'A541909',
  services: [
    Models::Shared::DmsAppointmentService.new(
      id: 'c5bb7847-bcef-4f3a-8ee0-0040560ff8b8',
      name: 'Customer concern',
      pay_type: Models::Shared::PayType::WARRANTY,
      technician_user_ids: []
    ),
    Models::Shared::DmsAppointmentService.new(
      complaint: 'Check engine light on',
      id: '55f28049-7999-4075-84f8-fb2284f16064',
      name: 'Customer concern',
      pay_type: Models::Shared::PayType::CUSTOMER,
      technician_user_ids: []
    ),
    Models::Shared::DmsAppointmentService.new(
      complaint: 'Due for service',
      id: '848fb0bc-5dc5-400b-9576-c663b3764c99',
      name: 'Customer concern',
      pay_type: Models::Shared::PayType::CUSTOMER,
      technician_user_ids: []
    ),
  ],
  start_at: DateTime.iso8601('2026-05-24T04:53:05.286Z'),
  status: Models::Shared::DmsAppointmentStatus::CANCELLED,
  transport_type: Models::Shared::TransportType::LOANER,
  updated_at: DateTime.iso8601('2025-04-16T03:04:34.746Z')
), connection_id: '<id>')

unless res.dms_appointment.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `dms_appointment`                                                                                                                                | [Models::Shared::DmsAppointment](../../models/shared/dmsappointment.md)                                                                          | :heavy_check_mark:                                                                                                                               | A service appointment (booking)                                                                                                                  |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreateDmsAppointmentQueryParamFields](../../models/operations/createdmsappointmentqueryparamfields.md)>            | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreateDmsAppointmentResponse)](../../models/operations/createdmsappointmentresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## create_dms_opcode

Creates a DmsOpcode. Provide the unified DmsOpcode fields in the request body; they are mapped to the provider's API. Returns the created DmsOpcode.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createDmsOpcode" method="post" path="/dms/{connection_id}/opcode" example="dms_opcode" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.dms.create_dms_opcode(dms_opcode: Models::Shared::DmsOpcode.new(
  category: 'Electrical',
  code: '02AUS',
  created_at: DateTime.iso8601('2021-01-12T19:03:17.545Z'),
  currency: 'USD',
  description: 'Oil and filter change',
  estimated_hours: 3.2,
  flat_rate_hours: 3.5,
  id: '29363da6-e770-4ba7-bb50-c8f41b639187',
  is_active: true,
  labor_rate_amount: 216.0,
  metadata: [],
  oem_code: '05604A3',
  parts: [],
  pay_type: Models::Shared::DmsOpcodePayType::CUSTOMER,
  skill_code: 'A',
  type: Models::Shared::DmsOpcodeType::LABOR,
  updated_at: DateTime.iso8601('2021-11-06T09:38:44.582Z')
), connection_id: '<id>')

unless res.dms_opcode.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `dms_opcode`                                                                                                                                     | [Models::Shared::DmsOpcode](../../models/shared/dmsopcode.md)                                                                                    | :heavy_check_mark:                                                                                                                               | A service operation code (labor operation, menu or standard repair time)                                                                         |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreateDmsOpcodeQueryParamFields](../../models/operations/createdmsopcodequeryparamfields.md)>                      | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreateDmsOpcodeResponse)](../../models/operations/createdmsopcoderesponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## create_dms_part

Creates a DmsPart. Provide the unified DmsPart fields in the request body; they are mapped to the provider's API. Returns the created DmsPart.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createDmsPart" method="post" path="/dms/{connection_id}/part" example="dms_part" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.dms.create_dms_part(dms_part: Models::Shared::DmsPart.new(
  bin_locations: [
    'S18-6',
  ],
  category: 'Ignition',
  cost_amount: 25.26,
  created_at: DateTime.iso8601('2020-07-02T08:18:03.858Z'),
  currency: 'USD',
  description: 'Cabin filter',
  id: '6865e0b3-ae34-4053-8886-d82f2580559f',
  last_sold_at: DateTime.iso8601('2020-11-24T09:59:50.121Z'),
  list_price_amount: 39.61,
  manufacturer_code: 'TOY',
  max_stock_quantity: 21.0,
  metadata: [],
  min_stock_quantity: 3.0,
  pack_quantity: 1.0,
  part_number: '73992-IM3FI',
  quantity_available: 13.0,
  quantity_on_hand: 15.0,
  quantity_on_order: 14.0,
  source_code: '30',
  trade_price_amount: 29.05,
  updated_at: DateTime.iso8601('2023-12-03T20:42:02.373Z')
), connection_id: '<id>')

unless res.dms_part.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `dms_part`                                                                                                                                       | [Models::Shared::DmsPart](../../models/shared/dmspart.md)                                                                                        | :heavy_check_mark:                                                                                                                               | A part in the dealer parts inventory                                                                                                             |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreateDmsPartQueryParamFields](../../models/operations/createdmspartqueryparamfields.md)>                          | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreateDmsPartResponse)](../../models/operations/createdmspartresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## create_dms_partsale

Creates a DmsPartsale. Provide the unified DmsPartsale fields in the request body; they are mapped to the provider's API. Returns the created DmsPartsale.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createDmsPartsale" method="post" path="/dms/{connection_id}/partsale" example="dms_partsale" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.dms.create_dms_partsale(dms_partsale: Models::Shared::DmsPartsale.new(
  cost_amount: 0.0,
  created_at: DateTime.iso8601('2023-05-22T03:39:30.335Z'),
  currency: 'USD',
  discount_amount: 0.0,
  freight_amount: 0.0,
  id: '7384ba17-8c44-4d09-914c-f920dc2d0372',
  lines: [
    Models::Shared::DmsPartline.new(
      id: '1f50fa05-192b-47a1-8200-d70d067dfdce',
      pay_type: Models::Shared::DmsPartlinePayType::CUSTOMER,
      quantity: 5.0,
      quantity_ordered: 5.0,
      total_amount: 491.45,
      unit_price_amount: 98.29
    ),
    Models::Shared::DmsPartline.new(
      id: '5702027f-0645-4982-a3c7-cb666e930ba2',
      pay_type: Models::Shared::DmsPartlinePayType::CUSTOMER,
      quantity: 2.0,
      quantity_ordered: 2.0,
      total_amount: 240.9,
      unit_price_amount: 120.45
    ),
    Models::Shared::DmsPartline.new(
      id: '5b5cc1ee-c327-4f14-a3c1-f86c5504506c',
      pay_type: Models::Shared::DmsPartlinePayType::CUSTOMER,
      quantity: 3.0,
      quantity_ordered: 3.0,
      total_amount: 249.54,
      unit_price_amount: 83.18
    ),
  ],
  metadata: [],
  number: 'P292867',
  pay_type: Models::Shared::DmsPartsalePayType::CUSTOMER,
  status: Models::Shared::DmsPartsaleStatus::VOIDED,
  subtotal_amount: 981.89,
  tax_amount: 68.73,
  total_amount: 1050.62,
  type: Models::Shared::DmsPartsaleType::SALE,
  updated_at: DateTime.iso8601('2026-05-05T01:05:53.186Z')
), connection_id: '<id>')

unless res.dms_partsale.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `dms_partsale`                                                                                                                                   | [Models::Shared::DmsPartsale](../../models/shared/dmspartsale.md)                                                                                | :heavy_check_mark:                                                                                                                               | A parts counter sale, quote or return                                                                                                            |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreateDmsPartsaleQueryParamFields](../../models/operations/createdmspartsalequeryparamfields.md)>                  | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreateDmsPartsaleResponse)](../../models/operations/createdmspartsaleresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## create_dms_repairorder

Creates a DmsRepairorder. Provide the unified DmsRepairorder fields in the request body; they are mapped to the provider's API. Returns the created DmsRepairorder.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createDmsRepairorder" method="post" path="/dms/{connection_id}/repairorder" example="dms_repairorder" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.dms.create_dms_repairorder(dms_repairorder: Models::Shared::DmsRepairorder.new(
  balance_amount: 3193.86,
  completed_at: DateTime.iso8601('2026-12-03T15:13:21.674Z'),
  created_at: DateTime.iso8601('2022-10-25T15:50:48.007Z'),
  currency: 'USD',
  discount_amount: 0.0,
  estimate_amount: 3264.0,
  id: '6eebd28d-541e-4252-bc43-ba39ca081640',
  jobs: [
    Models::Shared::DmsRepairorderJob.new(
      actual_hours: 3.6,
      cause: 'Scheduled maintenance',
      complaint: 'Due for service',
      correction: 'Aufero cumque vicinus aptus assumenda quis aptus.',
      id: 'f16cd48c-cc17-4066-8a70-dab822812be6',
      labor_amount: 681.6,
      labors: [
        Models::Shared::DmsRepairorderLabor.new(
          id: '860b03ad-8671-4283-bb0b-651566b834dc',
          pay_type: Models::Shared::DmsRepairorderLaborPayType::WARRANTY,
          rate_amount: 213.0,
          sold_hours: 3.2,
          technician_user_ids: [],
          total_amount: 681.6
        ),
      ],
      name: 'Customer concern',
      number: 'A',
      parts: [],
      parts_amount: 0.0,
      pay_type: Models::Shared::DmsRepairorderJobPayType::WARRANTY,
      sold_hours: 3.2,
      status: Models::Shared::DmsRepairorderJobStatus::COMPLETED,
      technician_user_ids: [],
      total_amount: 681.6
    ),
    Models::Shared::DmsRepairorderJob.new(
      actual_hours: 3.0,
      cause: 'Worn brake pads',
      complaint: 'Vibration at highway speed',
      correction: 'Somnus avaritia utroque vulnero ullam ancilla.',
      id: '9ee3f6d8-8319-4656-88e2-6076e262dbb5',
      labor_amount: 446.4,
      labors: [
        Models::Shared::DmsRepairorderLabor.new(
          id: 'bb9f9003-6f9c-4ea2-b81e-1c621d35e970',
          pay_type: Models::Shared::DmsRepairorderLaborPayType::WARRANTY,
          rate_amount: 144.0,
          sold_hours: 3.1,
          technician_user_ids: [],
          total_amount: 446.4
        ),
      ],
      name: 'Customer concern',
      number: 'B',
      parts: [
        Models::Shared::DmsPartline.new(
          id: 'bbf2d0e1-05ba-4bd5-a241-426982b30447',
          pay_type: Models::Shared::DmsPartlinePayType::WARRANTY,
          quantity: 4.0,
          quantity_ordered: 4.0,
          total_amount: 890.44,
          unit_price_amount: 222.61
        ),
        Models::Shared::DmsPartline.new(
          id: '948c6a34-1a54-4a9e-a301-ebde36feb138',
          pay_type: Models::Shared::DmsPartlinePayType::WARRANTY,
          quantity: 2.0,
          quantity_ordered: 2.0,
          total_amount: 216.18,
          unit_price_amount: 108.09
        ),
      ],
      parts_amount: 1106.6_200_000_000_001,
      pay_type: Models::Shared::DmsRepairorderJobPayType::WARRANTY,
      sold_hours: 3.1,
      status: Models::Shared::DmsRepairorderJobStatus::COMPLETED,
      technician_user_ids: [],
      total_amount: 1553.02
    ),
    Models::Shared::DmsRepairorderJob.new(
      actual_hours: 1.5,
      cause: 'Scheduled maintenance',
      complaint: 'Noise when braking',
      correction: 'Degero theca natus.',
      id: 'd6e4bb8d-d4a7-48ca-abba-9d413ee5138b',
      labor_amount: 232.4,
      labors: [
        Models::Shared::DmsRepairorderLabor.new(
          id: 'a63ad174-78ba-4a87-af98-7f27805cf90e',
          pay_type: Models::Shared::DmsRepairorderLaborPayType::CUSTOMER,
          rate_amount: 166.0,
          sold_hours: 1.4,
          technician_user_ids: [],
          total_amount: 232.4
        ),
      ],
      name: 'Customer concern',
      number: 'C',
      parts: [
        Models::Shared::DmsPartline.new(
          id: '2753ac4c-64d6-4a00-984f-9d968882f41a',
          pay_type: Models::Shared::DmsPartlinePayType::CUSTOMER,
          quantity: 1.0,
          quantity_ordered: 1.0,
          total_amount: 216.02,
          unit_price_amount: 216.02
        ),
        Models::Shared::DmsPartline.new(
          id: 'd3d1172b-4cdd-46b1-bc2b-b7a983d241d3',
          pay_type: Models::Shared::DmsPartlinePayType::CUSTOMER,
          quantity: 2.0,
          quantity_ordered: 2.0,
          total_amount: 358.16,
          unit_price_amount: 179.08
        ),
      ],
      parts_amount: 574.1_800_000_000_001,
      pay_type: Models::Shared::DmsRepairorderJobPayType::CUSTOMER,
      sold_hours: 1.4,
      status: Models::Shared::DmsRepairorderJobStatus::COMPLETED,
      technician_user_ids: [],
      total_amount: 806.58
    ),
  ],
  labor_amount: 1360.4,
  metadata: [],
  misc_amount: 35.0,
  number: '143398',
  odometer_in: 7776.0,
  odometer_out: 7776.0,
  odometer_unit: Models::Shared::DmsRepairorderOdometerUnit::MILES,
  opened_at: DateTime.iso8601('2025-02-19T13:49:25.512Z'),
  parts_amount: 1680.8_000_000_000_002,
  pay_type: Models::Shared::DmsRepairorderPayType::WARRANTY,
  promised_at: DateTime.iso8601('2025-02-20T21:49:25.512Z'),
  purchase_order_number: '182743',
  status: Models::Shared::DmsRepairorderStatus::COMPLETED,
  sublet_amount: 0.0,
  tag_number: '758',
  tax_amount: 117.66,
  technician_user_ids: [],
  total_amount: 3193.86,
  totals: [
    Models::Shared::DmsRepairorderTotal.new(
      discount_amount: 0.0,
      labor_amount: 232.4,
      parts_amount: 574.1_800_000_000_001,
      pay_type: Models::Shared::DmsRepairorderTotalPayType::CUSTOMER,
      sublet_amount: 0.0,
      total_amount: 806.58
    ),
    Models::Shared::DmsRepairorderTotal.new(
      discount_amount: 0.0,
      labor_amount: 1128.0,
      parts_amount: 1106.6_200_000_000_001,
      pay_type: Models::Shared::DmsRepairorderTotalPayType::WARRANTY,
      sublet_amount: 0.0,
      total_amount: 2234.62
    ),
  ],
  transport_type: Models::Shared::DmsRepairorderTransportType::LOANER,
  updated_at: DateTime.iso8601('2025-12-13T19:46:02.668Z')
), connection_id: '<id>')

unless res.dms_repairorder.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `dms_repairorder`                                                                                                                                | [Models::Shared::DmsRepairorder](../../models/shared/dmsrepairorder.md)                                                                          | :heavy_check_mark:                                                                                                                               | A service repair order (work order) for one vehicle visit                                                                                        |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreateDmsRepairorderQueryParamFields](../../models/operations/createdmsrepairorderqueryparamfields.md)>            | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreateDmsRepairorderResponse)](../../models/operations/createdmsrepairorderresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## create_dms_vehicle

Creates a DmsVehicle. Provide the unified DmsVehicle fields in the request body; they are mapped to the provider's API. Returns the created DmsVehicle.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createDmsVehicle" method="post" path="/dms/{connection_id}/vehicle" example="dms_vehicle" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.dms.create_dms_vehicle(dms_vehicle: Models::Shared::DmsVehicle.new(
  body_style: 'Pickup',
  condition: Models::Shared::Condition::NEW,
  cost_amount: 26_498.0,
  created_at: DateTime.iso8601('2021-02-03T08:01:58.559Z'),
  currency: 'USD',
  description: '2023 Citroën Silverado',
  exterior_color: 'lavender',
  fuel_type: Models::Shared::FuelType::ELECTRIC,
  id: '8334aa3f-694c-4b50-970a-8878065a369b',
  image_urls: [
    'https://picsum.photos/seed/tOUr5K/1358/1877',
  ],
  interior_color: 'Black',
  internet_price_amount: 29_526.0,
  is_active: true,
  is_certified: false,
  is_inventory: true,
  is_published: false,
  make: 'Citroën',
  metadata: [],
  model: 'Silverado',
  model_code: 'PMU8KI',
  msrp_amount: 33_100.0,
  odometer: 1.0,
  odometer_unit: Models::Shared::DmsVehicleOdometerUnit::MILES,
  options: [
    Models::Shared::DmsVehicleOption.new(
      code: 'SXE',
      cost_amount: 250.0,
      description: 'Tow package',
      price_amount: 1400.0,
      type: Models::Shared::DmsVehicleOptionType::DEALER
    ),
    Models::Shared::DmsVehicleOption.new(
      code: '458',
      cost_amount: 700.0,
      description: 'Tow package',
      price_amount: 600.0,
      type: Models::Shared::DmsVehicleOptionType::DEALER
    ),
  ],
  price_amount: 29_926.0,
  received_at: DateTime.iso8601('2021-02-03T08:01:58.559Z'),
  status: Models::Shared::DmsVehicleStatus::OTHER,
  stock_number: 'N24959',
  transmission: 'Manual',
  trim: 'Base',
  type: Models::Shared::DmsVehicleType::SUV,
  updated_at: DateTime.iso8601('2023-11-13T00:05:29.665Z'),
  vin: 'C29ZDU474DDR70955',
  warranty_expires_at: DateTime.iso8601('2022-03-28T09:10:09.889Z'),
  year: 2023.0
), connection_id: '<id>')

unless res.dms_vehicle.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `dms_vehicle`                                                                                                                                    | [Models::Shared::DmsVehicle](../../models/shared/dmsvehicle.md)                                                                                  | :heavy_check_mark:                                                                                                                               | A vehicle or other dealer unit: dealer stock or a customer-owned vehicle seen by service                                                         |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreateDmsVehicleQueryParamFields](../../models/operations/createdmsvehiclequeryparamfields.md)>                    | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreateDmsVehicleResponse)](../../models/operations/createdmsvehicleresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## create_dms_vehiclesale

Creates a DmsVehiclesale. Provide the unified DmsVehiclesale fields in the request body; they are mapped to the provider's API. Returns the created DmsVehiclesale.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="createDmsVehiclesale" method="post" path="/dms/{connection_id}/vehiclesale" example="dms_vehiclesale" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.dms.create_dms_vehiclesale(dms_vehiclesale: Models::Shared::DmsVehiclesale.new(
  back_gross_amount: 4565.0,
  created_at: DateTime.iso8601('2020-04-02T08:14:56.150Z'),
  currency: 'USD',
  down_payment_amount: 6700.0,
  fees: [
    Models::Shared::DmsVehiclesaleFee.new(
      cost_amount: 0.0,
      is_capitalized: true,
      name: 'Documentation fee',
      price_amount: 499.0
    ),
    Models::Shared::DmsVehiclesaleFee.new(
      is_capitalized: false,
      name: 'Title and registration',
      price_amount: 392.0
    ),
  ],
  finance: Models::Shared::PropertyDmsVehiclesaleFinance.new(
    financed_amount: 0.0,
    first_payment_at: DateTime.iso8601('2022-08-23T13:56:14.636Z'),
    interest_rate: 6.68,
    lender_name: 'Mueller, Yundt and Murray Financial',
    payment_amount: 339.0,
    payment_frequency: Models::Shared::PaymentFrequency::MONTHLY,
    term_months: 72.0
  ),
  finance_type: Models::Shared::FinanceType::FINANCE,
  id: 'afb262c3-22f1-45fe-b7b8-6a35100e81e9',
  metadata: [],
  number: 'D84591',
  products: [
    Models::Shared::DmsVehiclesaleProduct.new(
      contract_number: 'B7JN10GVB7',
      cost_amount: 1320.0,
      name: 'Tire & Wheel',
      price_amount: 3300.0,
      provider: 'Renner and Sons',
      term_months: 60.0,
      type: Models::Shared::DmsVehiclesaleProductType::PROTECTION
    ),
    Models::Shared::DmsVehiclesaleProduct.new(
      contract_number: 'VIZU7K3VRU',
      cost_amount: 1115.0,
      deductible_amount: 100.0,
      name: 'Platinum Vehicle Service Contract',
      price_amount: 3700.0,
      provider: 'Frami, Wisozk and Gleichner',
      term_months: 72.0,
      type: Models::Shared::DmsVehiclesaleProductType::SERVICE_CONTRACT
    ),
  ],
  rebate_amount: 500.0,
  sold_at: DateTime.iso8601('2022-08-21T22:40:40.349Z'),
  source: 'Website',
  status: Models::Shared::DmsVehiclesaleStatus::SOLD,
  tax_amount: 0.0,
  taxes: [
    Models::Shared::DmsVehiclesaleTax.new(
      name: 'State sales tax',
      rate: 8.25,
      total_amount: 0.0
    ),
  ],
  total_amount: 7891.0,
  trade_ins: [],
  type: Models::Shared::DmsVehiclesaleType::RETAIL,
  updated_at: DateTime.iso8601('2025-05-02T00:29:42.769Z'),
  vehicles: []
), connection_id: '<id>')

unless res.dms_vehiclesale.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `dms_vehiclesale`                                                                                                                                | [Models::Shared::DmsVehiclesale](../../models/shared/dmsvehiclesale.md)                                                                          | :heavy_check_mark:                                                                                                                               | A vehicle sale or deal (retail, wholesale, fleet or dealer trade)                                                                                |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::CreateDmsVehiclesaleQueryParamFields](../../models/operations/createdmsvehiclesalequeryparamfields.md)>            | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::CreateDmsVehiclesaleResponse)](../../models/operations/createdmsvehiclesaleresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_dms_appointment

Retrieves a single DmsAppointment by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getDmsAppointment" method="get" path="/dms/{connection_id}/appointment/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.dms.get_dms_appointment(connection_id: '<id>', id: '<id>')

unless res.dms_appointment.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Appointment                                                                                                                            |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetDmsAppointmentQueryParamFields](../../models/operations/getdmsappointmentqueryparamfields.md)>                  | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetDmsAppointmentResponse)](../../models/operations/getdmsappointmentresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_dms_opcode

Retrieves a single DmsOpcode by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getDmsOpcode" method="get" path="/dms/{connection_id}/opcode/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.dms.get_dms_opcode(connection_id: '<id>', id: '<id>')

unless res.dms_opcode.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Opcode                                                                                                                                 |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetDmsOpcodeQueryParamFields](../../models/operations/getdmsopcodequeryparamfields.md)>                            | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetDmsOpcodeResponse)](../../models/operations/getdmsopcoderesponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_dms_part

Retrieves a single DmsPart by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getDmsPart" method="get" path="/dms/{connection_id}/part/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.dms.get_dms_part(connection_id: '<id>', id: '<id>')

unless res.dms_part.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Part                                                                                                                                   |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetDmsPartQueryParamFields](../../models/operations/getdmspartqueryparamfields.md)>                                | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetDmsPartResponse)](../../models/operations/getdmspartresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_dms_partsale

Retrieves a single DmsPartsale by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getDmsPartsale" method="get" path="/dms/{connection_id}/partsale/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.dms.get_dms_partsale(connection_id: '<id>', id: '<id>')

unless res.dms_partsale.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Partsale                                                                                                                               |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetDmsPartsaleQueryParamFields](../../models/operations/getdmspartsalequeryparamfields.md)>                        | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetDmsPartsaleResponse)](../../models/operations/getdmspartsaleresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_dms_repairorder

Retrieves a single DmsRepairorder by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getDmsRepairorder" method="get" path="/dms/{connection_id}/repairorder/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.dms.get_dms_repairorder(connection_id: '<id>', id: '<id>')

unless res.dms_repairorder.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Repairorder                                                                                                                            |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetDmsRepairorderQueryParamFields](../../models/operations/getdmsrepairorderqueryparamfields.md)>                  | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetDmsRepairorderResponse)](../../models/operations/getdmsrepairorderresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_dms_vehicle

Retrieves a single DmsVehicle by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getDmsVehicle" method="get" path="/dms/{connection_id}/vehicle/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.dms.get_dms_vehicle(connection_id: '<id>', id: '<id>')

unless res.dms_vehicle.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Vehicle                                                                                                                                |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetDmsVehicleQueryParamFields](../../models/operations/getdmsvehiclequeryparamfields.md)>                          | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetDmsVehicleResponse)](../../models/operations/getdmsvehicleresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## get_dms_vehiclesale

Retrieves a single DmsVehiclesale by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getDmsVehiclesale" method="get" path="/dms/{connection_id}/vehiclesale/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.dms.get_dms_vehiclesale(connection_id: '<id>', id: '<id>')

unless res.dms_vehiclesale.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`                                                                                                                                  | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `id`                                                                                                                                             | *::String*                                                                                                                                       | :heavy_check_mark:                                                                                                                               | ID of the Vehiclesale                                                                                                                            |
| `fields_`                                                                                                                                        | T::Array<[Models::Operations::GetDmsVehiclesaleQueryParamFields](../../models/operations/getdmsvehiclesalequeryparamfields.md)>                  | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *T.nilable(::String)*                                                                                                                            | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |

### Response

**[T.nilable(Models::Operations::GetDmsVehiclesaleResponse)](../../models/operations/getdmsvehiclesaleresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_dms_appointments

Returns a list of DmsAppointments. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listDmsAppointments" method="get" path="/dms/{connection_id}/appointment" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListDmsAppointmentsRequest.new(
  connection_id: '<id>'
)
res = s.dms.list_dms_appointments(request: req)

unless res.dms_appointments.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                               | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `request`                                                                                               | [Models::Operations::ListDmsAppointmentsRequest](../../models/operations/listdmsappointmentsrequest.md) | :heavy_check_mark:                                                                                      | The request object to use for the request.                                                              |

### Response

**[T.nilable(Models::Operations::ListDmsAppointmentsResponse)](../../models/operations/listdmsappointmentsresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_dms_opcodes

Returns a list of DmsOpcodes. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listDmsOpcodes" method="get" path="/dms/{connection_id}/opcode" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListDmsOpcodesRequest.new(
  connection_id: '<id>'
)
res = s.dms.list_dms_opcodes(request: req)

unless res.dms_opcodes.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [Models::Operations::ListDmsOpcodesRequest](../../models/operations/listdmsopcodesrequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[T.nilable(Models::Operations::ListDmsOpcodesResponse)](../../models/operations/listdmsopcodesresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_dms_parts

Returns a list of DmsParts. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listDmsParts" method="get" path="/dms/{connection_id}/part" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListDmsPartsRequest.new(
  connection_id: '<id>'
)
res = s.dms.list_dms_parts(request: req)

unless res.dms_parts.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [Models::Operations::ListDmsPartsRequest](../../models/operations/listdmspartsrequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[T.nilable(Models::Operations::ListDmsPartsResponse)](../../models/operations/listdmspartsresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_dms_partsales

Returns a list of DmsPartsales. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listDmsPartsales" method="get" path="/dms/{connection_id}/partsale" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListDmsPartsalesRequest.new(
  connection_id: '<id>'
)
res = s.dms.list_dms_partsales(request: req)

unless res.dms_partsales.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [Models::Operations::ListDmsPartsalesRequest](../../models/operations/listdmspartsalesrequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[T.nilable(Models::Operations::ListDmsPartsalesResponse)](../../models/operations/listdmspartsalesresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_dms_repairorders

Returns a list of DmsRepairorders. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listDmsRepairorders" method="get" path="/dms/{connection_id}/repairorder" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListDmsRepairordersRequest.new(
  connection_id: '<id>'
)
res = s.dms.list_dms_repairorders(request: req)

unless res.dms_repairorders.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                               | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `request`                                                                                               | [Models::Operations::ListDmsRepairordersRequest](../../models/operations/listdmsrepairordersrequest.md) | :heavy_check_mark:                                                                                      | The request object to use for the request.                                                              |

### Response

**[T.nilable(Models::Operations::ListDmsRepairordersResponse)](../../models/operations/listdmsrepairordersresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_dms_vehicles

Returns a list of DmsVehicles. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listDmsVehicles" method="get" path="/dms/{connection_id}/vehicle" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListDmsVehiclesRequest.new(
  connection_id: '<id>'
)
res = s.dms.list_dms_vehicles(request: req)

unless res.dms_vehicles.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `request`                                                                                       | [Models::Operations::ListDmsVehiclesRequest](../../models/operations/listdmsvehiclesrequest.md) | :heavy_check_mark:                                                                              | The request object to use for the request.                                                      |

### Response

**[T.nilable(Models::Operations::ListDmsVehiclesResponse)](../../models/operations/listdmsvehiclesresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## list_dms_vehiclesales

Returns a list of DmsVehiclesales. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="listDmsVehiclesales" method="get" path="/dms/{connection_id}/vehiclesale" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::ListDmsVehiclesalesRequest.new(
  connection_id: '<id>'
)
res = s.dms.list_dms_vehiclesales(request: req)

unless res.dms_vehiclesales.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                               | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `request`                                                                                               | [Models::Operations::ListDmsVehiclesalesRequest](../../models/operations/listdmsvehiclesalesrequest.md) | :heavy_check_mark:                                                                                      | The request object to use for the request.                                                              |

### Response

**[T.nilable(Models::Operations::ListDmsVehiclesalesResponse)](../../models/operations/listdmsvehiclesalesresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_dms_appointment

Updates the DmsAppointment identified by `id`. Provide the unified DmsAppointment fields to change in the request body.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchDmsAppointment" method="patch" path="/dms/{connection_id}/appointment/{id}" example="dms_appointment" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchDmsAppointmentRequest.new(
  dms_appointment: Models::Shared::DmsAppointment.new(
    created_at: DateTime.iso8601('2023-10-16T02:56:45.127Z'),
    end_at: DateTime.iso8601('2026-05-24T11:53:05.296Z'),
    id: 'f9611524-8c38-419a-a155-3e0817d6353e',
    metadata: [],
    notes: 'Soluta conitor timidus confero.',
    number: 'A541909',
    services: [
      Models::Shared::DmsAppointmentService.new(
        id: 'ac25065e-084c-4ac1-b879-067cd99625de',
        name: 'Customer concern',
        pay_type: Models::Shared::PayType::WARRANTY,
        technician_user_ids: []
      ),
      Models::Shared::DmsAppointmentService.new(
        complaint: 'Check engine light on',
        id: '1a55f393-2dd8-4663-93d8-3ca8cb32b251',
        name: 'Customer concern',
        pay_type: Models::Shared::PayType::CUSTOMER,
        technician_user_ids: []
      ),
      Models::Shared::DmsAppointmentService.new(
        complaint: 'Due for service',
        id: '8f82a898-bf7d-45ae-86ef-cf84f2665049',
        name: 'Customer concern',
        pay_type: Models::Shared::PayType::CUSTOMER,
        technician_user_ids: []
      ),
    ],
    start_at: DateTime.iso8601('2026-05-24T04:53:05.296Z'),
    status: Models::Shared::DmsAppointmentStatus::CANCELLED,
    transport_type: Models::Shared::TransportType::LOANER,
    updated_at: DateTime.iso8601('2025-04-16T03:04:34.752Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.dms.patch_dms_appointment(request: req)

unless res.dms_appointment.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                               | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `request`                                                                                               | [Models::Operations::PatchDmsAppointmentRequest](../../models/operations/patchdmsappointmentrequest.md) | :heavy_check_mark:                                                                                      | The request object to use for the request.                                                              |

### Response

**[T.nilable(Models::Operations::PatchDmsAppointmentResponse)](../../models/operations/patchdmsappointmentresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_dms_opcode

Updates the DmsOpcode identified by `id`. Provide the unified DmsOpcode fields to change in the request body.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchDmsOpcode" method="patch" path="/dms/{connection_id}/opcode/{id}" example="dms_opcode" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchDmsOpcodeRequest.new(
  dms_opcode: Models::Shared::DmsOpcode.new(
    category: 'Electrical',
    code: '02AUS',
    created_at: DateTime.iso8601('2021-01-12T19:03:17.545Z'),
    currency: 'USD',
    description: 'Oil and filter change',
    estimated_hours: 3.2,
    flat_rate_hours: 3.5,
    id: '07737c45-2ce2-4368-8224-a27193af2ca9',
    is_active: true,
    labor_rate_amount: 216.0,
    metadata: [],
    oem_code: '05604A3',
    parts: [],
    pay_type: Models::Shared::DmsOpcodePayType::CUSTOMER,
    skill_code: 'A',
    type: Models::Shared::DmsOpcodeType::LABOR,
    updated_at: DateTime.iso8601('2021-11-06T09:38:44.583Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.dms.patch_dms_opcode(request: req)

unless res.dms_opcode.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [Models::Operations::PatchDmsOpcodeRequest](../../models/operations/patchdmsopcoderequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[T.nilable(Models::Operations::PatchDmsOpcodeResponse)](../../models/operations/patchdmsopcoderesponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_dms_part

Updates the DmsPart identified by `id`. Provide the unified DmsPart fields to change in the request body.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchDmsPart" method="patch" path="/dms/{connection_id}/part/{id}" example="dms_part" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchDmsPartRequest.new(
  dms_part: Models::Shared::DmsPart.new(
    bin_locations: [
      'S18-6',
    ],
    category: 'Ignition',
    cost_amount: 25.26,
    created_at: DateTime.iso8601('2020-07-02T08:18:03.858Z'),
    currency: 'USD',
    description: 'Cabin filter',
    id: '394de525-e2dc-4575-880b-2a6237276a95',
    last_sold_at: DateTime.iso8601('2020-11-24T09:59:50.121Z'),
    list_price_amount: 39.61,
    manufacturer_code: 'TOY',
    max_stock_quantity: 21.0,
    metadata: [],
    min_stock_quantity: 3.0,
    pack_quantity: 1.0,
    part_number: '73992-IM3FI',
    quantity_available: 13.0,
    quantity_on_hand: 15.0,
    quantity_on_order: 14.0,
    source_code: '30',
    trade_price_amount: 29.05,
    updated_at: DateTime.iso8601('2023-12-03T20:42:02.376Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.dms.patch_dms_part(request: req)

unless res.dms_part.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [Models::Operations::PatchDmsPartRequest](../../models/operations/patchdmspartrequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[T.nilable(Models::Operations::PatchDmsPartResponse)](../../models/operations/patchdmspartresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_dms_partsale

Updates the DmsPartsale identified by `id`. Provide the unified DmsPartsale fields to change in the request body.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchDmsPartsale" method="patch" path="/dms/{connection_id}/partsale/{id}" example="dms_partsale" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchDmsPartsaleRequest.new(
  dms_partsale: Models::Shared::DmsPartsale.new(
    cost_amount: 0.0,
    created_at: DateTime.iso8601('2023-05-22T03:39:30.335Z'),
    currency: 'USD',
    discount_amount: 0.0,
    freight_amount: 0.0,
    id: '9d6edf85-a489-4aca-94c2-0cb6a863f251',
    lines: [
      Models::Shared::DmsPartline.new(
        id: '140e6ac3-4119-4b31-ae62-b2c6dd6dc2d3',
        pay_type: Models::Shared::DmsPartlinePayType::CUSTOMER,
        quantity: 5.0,
        quantity_ordered: 5.0,
        total_amount: 491.45,
        unit_price_amount: 98.29
      ),
      Models::Shared::DmsPartline.new(
        id: '8d086b9f-48b0-42c8-add9-aa8cd7f711fa',
        pay_type: Models::Shared::DmsPartlinePayType::CUSTOMER,
        quantity: 2.0,
        quantity_ordered: 2.0,
        total_amount: 240.9,
        unit_price_amount: 120.45
      ),
      Models::Shared::DmsPartline.new(
        id: '65b2c59a-c9c2-42a7-8251-3827596a47ba',
        pay_type: Models::Shared::DmsPartlinePayType::CUSTOMER,
        quantity: 3.0,
        quantity_ordered: 3.0,
        total_amount: 249.54,
        unit_price_amount: 83.18
      ),
    ],
    metadata: [],
    number: 'P292867',
    pay_type: Models::Shared::DmsPartsalePayType::CUSTOMER,
    status: Models::Shared::DmsPartsaleStatus::VOIDED,
    subtotal_amount: 981.89,
    tax_amount: 68.73,
    total_amount: 1050.62,
    type: Models::Shared::DmsPartsaleType::SALE,
    updated_at: DateTime.iso8601('2026-05-05T01:05:53.196Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.dms.patch_dms_partsale(request: req)

unless res.dms_partsale.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [Models::Operations::PatchDmsPartsaleRequest](../../models/operations/patchdmspartsalerequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[T.nilable(Models::Operations::PatchDmsPartsaleResponse)](../../models/operations/patchdmspartsaleresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_dms_repairorder

Updates the DmsRepairorder identified by `id`. Provide the unified DmsRepairorder fields to change in the request body.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchDmsRepairorder" method="patch" path="/dms/{connection_id}/repairorder/{id}" example="dms_repairorder" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchDmsRepairorderRequest.new(
  dms_repairorder: Models::Shared::DmsRepairorder.new(
    balance_amount: 3193.86,
    completed_at: DateTime.iso8601('2026-12-03T15:13:21.696Z'),
    created_at: DateTime.iso8601('2022-10-25T15:50:48.007Z'),
    currency: 'USD',
    discount_amount: 0.0,
    estimate_amount: 3264.0,
    id: '03459a15-6b12-46e5-8e60-b99117769aa3',
    jobs: [
      Models::Shared::DmsRepairorderJob.new(
        actual_hours: 3.6,
        cause: 'Scheduled maintenance',
        complaint: 'Due for service',
        correction: 'Aufero cumque vicinus aptus assumenda quis aptus.',
        id: '69ecab7c-4864-4b86-bcfc-b94b8929bf24',
        labor_amount: 681.6,
        labors: [
          Models::Shared::DmsRepairorderLabor.new(
            id: '7b295e11-753d-4438-8501-f794cdf04091',
            pay_type: Models::Shared::DmsRepairorderLaborPayType::WARRANTY,
            rate_amount: 213.0,
            sold_hours: 3.2,
            technician_user_ids: [],
            total_amount: 681.6
          ),
        ],
        name: 'Customer concern',
        number: 'A',
        parts: [],
        parts_amount: 0.0,
        pay_type: Models::Shared::DmsRepairorderJobPayType::WARRANTY,
        sold_hours: 3.2,
        status: Models::Shared::DmsRepairorderJobStatus::COMPLETED,
        technician_user_ids: [],
        total_amount: 681.6
      ),
      Models::Shared::DmsRepairorderJob.new(
        actual_hours: 3.0,
        cause: 'Worn brake pads',
        complaint: 'Vibration at highway speed',
        correction: 'Somnus avaritia utroque vulnero ullam ancilla.',
        id: '2fd902c0-0bab-45da-9d7d-fbb597170dc0',
        labor_amount: 446.4,
        labors: [
          Models::Shared::DmsRepairorderLabor.new(
            id: '155e3cc2-7c34-4f6f-a838-43ad8efaa974',
            pay_type: Models::Shared::DmsRepairorderLaborPayType::WARRANTY,
            rate_amount: 144.0,
            sold_hours: 3.1,
            technician_user_ids: [],
            total_amount: 446.4
          ),
        ],
        name: 'Customer concern',
        number: 'B',
        parts: [
          Models::Shared::DmsPartline.new(
            id: '237ebae5-49b1-483c-8775-84e9e853816e',
            pay_type: Models::Shared::DmsPartlinePayType::WARRANTY,
            quantity: 4.0,
            quantity_ordered: 4.0,
            total_amount: 890.44,
            unit_price_amount: 222.61
          ),
          Models::Shared::DmsPartline.new(
            id: 'ae7e6d45-dc06-4633-9c70-c2c78d68b06f',
            pay_type: Models::Shared::DmsPartlinePayType::WARRANTY,
            quantity: 2.0,
            quantity_ordered: 2.0,
            total_amount: 216.18,
            unit_price_amount: 108.09
          ),
        ],
        parts_amount: 1106.6_200_000_000_001,
        pay_type: Models::Shared::DmsRepairorderJobPayType::WARRANTY,
        sold_hours: 3.1,
        status: Models::Shared::DmsRepairorderJobStatus::COMPLETED,
        technician_user_ids: [],
        total_amount: 1553.02
      ),
      Models::Shared::DmsRepairorderJob.new(
        actual_hours: 1.5,
        cause: 'Scheduled maintenance',
        complaint: 'Noise when braking',
        correction: 'Degero theca natus.',
        id: '98df4ee6-8e43-421a-9607-504f019ca8fa',
        labor_amount: 232.4,
        labors: [
          Models::Shared::DmsRepairorderLabor.new(
            id: '457c84ee-92af-49a5-8109-47d7e066209c',
            pay_type: Models::Shared::DmsRepairorderLaborPayType::CUSTOMER,
            rate_amount: 166.0,
            sold_hours: 1.4,
            technician_user_ids: [],
            total_amount: 232.4
          ),
        ],
        name: 'Customer concern',
        number: 'C',
        parts: [
          Models::Shared::DmsPartline.new(
            id: 'ec03331e-2dea-40b3-bf84-a6e0f939b293',
            pay_type: Models::Shared::DmsPartlinePayType::CUSTOMER,
            quantity: 1.0,
            quantity_ordered: 1.0,
            total_amount: 216.02,
            unit_price_amount: 216.02
          ),
          Models::Shared::DmsPartline.new(
            id: 'be6cde29-b19d-4f7b-85cb-63953de32d79',
            pay_type: Models::Shared::DmsPartlinePayType::CUSTOMER,
            quantity: 2.0,
            quantity_ordered: 2.0,
            total_amount: 358.16,
            unit_price_amount: 179.08
          ),
        ],
        parts_amount: 574.1_800_000_000_001,
        pay_type: Models::Shared::DmsRepairorderJobPayType::CUSTOMER,
        sold_hours: 1.4,
        status: Models::Shared::DmsRepairorderJobStatus::COMPLETED,
        technician_user_ids: [],
        total_amount: 806.58
      ),
    ],
    labor_amount: 1360.4,
    metadata: [],
    misc_amount: 35.0,
    number: '143398',
    odometer_in: 7776.0,
    odometer_out: 7776.0,
    odometer_unit: Models::Shared::DmsRepairorderOdometerUnit::MILES,
    opened_at: DateTime.iso8601('2025-02-19T13:49:25.525Z'),
    parts_amount: 1680.8_000_000_000_002,
    pay_type: Models::Shared::DmsRepairorderPayType::WARRANTY,
    promised_at: DateTime.iso8601('2025-02-20T21:49:25.525Z'),
    purchase_order_number: '182743',
    status: Models::Shared::DmsRepairorderStatus::COMPLETED,
    sublet_amount: 0.0,
    tag_number: '758',
    tax_amount: 117.66,
    technician_user_ids: [],
    total_amount: 3193.86,
    totals: [
      Models::Shared::DmsRepairorderTotal.new(
        discount_amount: 0.0,
        labor_amount: 232.4,
        parts_amount: 574.1_800_000_000_001,
        pay_type: Models::Shared::DmsRepairorderTotalPayType::CUSTOMER,
        sublet_amount: 0.0,
        total_amount: 806.58
      ),
      Models::Shared::DmsRepairorderTotal.new(
        discount_amount: 0.0,
        labor_amount: 1128.0,
        parts_amount: 1106.6_200_000_000_001,
        pay_type: Models::Shared::DmsRepairorderTotalPayType::WARRANTY,
        sublet_amount: 0.0,
        total_amount: 2234.62
      ),
    ],
    transport_type: Models::Shared::DmsRepairorderTransportType::LOANER,
    updated_at: DateTime.iso8601('2025-12-13T19:46:02.685Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.dms.patch_dms_repairorder(request: req)

unless res.dms_repairorder.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                               | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `request`                                                                                               | [Models::Operations::PatchDmsRepairorderRequest](../../models/operations/patchdmsrepairorderrequest.md) | :heavy_check_mark:                                                                                      | The request object to use for the request.                                                              |

### Response

**[T.nilable(Models::Operations::PatchDmsRepairorderResponse)](../../models/operations/patchdmsrepairorderresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_dms_vehicle

Updates the DmsVehicle identified by `id`. Provide the unified DmsVehicle fields to change in the request body.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchDmsVehicle" method="patch" path="/dms/{connection_id}/vehicle/{id}" example="dms_vehicle" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchDmsVehicleRequest.new(
  dms_vehicle: Models::Shared::DmsVehicle.new(
    body_style: 'Pickup',
    condition: Models::Shared::Condition::NEW,
    cost_amount: 26_498.0,
    created_at: DateTime.iso8601('2021-02-03T08:01:58.559Z'),
    currency: 'USD',
    description: '2023 Citroën Silverado',
    exterior_color: 'lavender',
    fuel_type: Models::Shared::FuelType::ELECTRIC,
    id: 'e4eab5f1-6c72-42c1-b007-7480ddc353db',
    image_urls: [
      'https://picsum.photos/seed/tOUr5K/1358/1877',
    ],
    interior_color: 'Black',
    internet_price_amount: 29_526.0,
    is_active: true,
    is_certified: false,
    is_inventory: true,
    is_published: false,
    make: 'Citroën',
    metadata: [],
    model: 'Silverado',
    model_code: 'PMU8KI',
    msrp_amount: 33_100.0,
    odometer: 1.0,
    odometer_unit: Models::Shared::DmsVehicleOdometerUnit::MILES,
    options: [
      Models::Shared::DmsVehicleOption.new(
        code: 'SXE',
        cost_amount: 250.0,
        description: 'Tow package',
        price_amount: 1400.0,
        type: Models::Shared::DmsVehicleOptionType::DEALER
      ),
      Models::Shared::DmsVehicleOption.new(
        code: '458',
        cost_amount: 700.0,
        description: 'Tow package',
        price_amount: 600.0,
        type: Models::Shared::DmsVehicleOptionType::DEALER
      ),
    ],
    price_amount: 29_926.0,
    received_at: DateTime.iso8601('2021-02-03T08:01:58.559Z'),
    status: Models::Shared::DmsVehicleStatus::OTHER,
    stock_number: 'N24959',
    transmission: 'Manual',
    trim: 'Base',
    type: Models::Shared::DmsVehicleType::SUV,
    updated_at: DateTime.iso8601('2023-11-13T00:05:29.675Z'),
    vin: 'C29ZDU474DDR70955',
    warranty_expires_at: DateTime.iso8601('2022-03-28T09:10:09.889Z'),
    year: 2023.0
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.dms.patch_dms_vehicle(request: req)

unless res.dms_vehicle.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `request`                                                                                       | [Models::Operations::PatchDmsVehicleRequest](../../models/operations/patchdmsvehiclerequest.md) | :heavy_check_mark:                                                                              | The request object to use for the request.                                                      |

### Response

**[T.nilable(Models::Operations::PatchDmsVehicleResponse)](../../models/operations/patchdmsvehicleresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## patch_dms_vehiclesale

Updates the DmsVehiclesale identified by `id`. Provide the unified DmsVehiclesale fields to change in the request body.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="patchDmsVehiclesale" method="patch" path="/dms/{connection_id}/vehiclesale/{id}" example="dms_vehiclesale" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::PatchDmsVehiclesaleRequest.new(
  dms_vehiclesale: Models::Shared::DmsVehiclesale.new(
    back_gross_amount: 4565.0,
    created_at: DateTime.iso8601('2020-04-02T08:14:56.150Z'),
    currency: 'USD',
    down_payment_amount: 6700.0,
    fees: [
      Models::Shared::DmsVehiclesaleFee.new(
        cost_amount: 0.0,
        is_capitalized: true,
        name: 'Documentation fee',
        price_amount: 499.0
      ),
      Models::Shared::DmsVehiclesaleFee.new(
        is_capitalized: false,
        name: 'Title and registration',
        price_amount: 392.0
      ),
    ],
    finance: Models::Shared::PropertyDmsVehiclesaleFinance.new(
      financed_amount: 0.0,
      first_payment_at: DateTime.iso8601('2022-08-23T13:56:14.644Z'),
      interest_rate: 6.68,
      lender_name: 'Mueller, Yundt and Murray Financial',
      payment_amount: 339.0,
      payment_frequency: Models::Shared::PaymentFrequency::MONTHLY,
      term_months: 72.0
    ),
    finance_type: Models::Shared::FinanceType::FINANCE,
    id: 'b3ef23da-58ba-4c35-b5ac-83aff2d3281f',
    metadata: [],
    number: 'D84591',
    products: [
      Models::Shared::DmsVehiclesaleProduct.new(
        contract_number: 'B7JN10GVB7',
        cost_amount: 1320.0,
        name: 'Tire & Wheel',
        price_amount: 3300.0,
        provider: 'Renner and Sons',
        term_months: 60.0,
        type: Models::Shared::DmsVehiclesaleProductType::PROTECTION
      ),
      Models::Shared::DmsVehiclesaleProduct.new(
        contract_number: 'VIZU7K3VRU',
        cost_amount: 1115.0,
        deductible_amount: 100.0,
        name: 'Platinum Vehicle Service Contract',
        price_amount: 3700.0,
        provider: 'Frami, Wisozk and Gleichner',
        term_months: 72.0,
        type: Models::Shared::DmsVehiclesaleProductType::SERVICE_CONTRACT
      ),
    ],
    rebate_amount: 500.0,
    sold_at: DateTime.iso8601('2022-08-21T22:40:40.357Z'),
    source: 'Website',
    status: Models::Shared::DmsVehiclesaleStatus::SOLD,
    tax_amount: 0.0,
    taxes: [
      Models::Shared::DmsVehiclesaleTax.new(
        name: 'State sales tax',
        rate: 8.25,
        total_amount: 0.0
      ),
    ],
    total_amount: 7891.0,
    trade_ins: [],
    type: Models::Shared::DmsVehiclesaleType::RETAIL,
    updated_at: DateTime.iso8601('2025-05-02T00:29:42.785Z'),
    vehicles: []
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.dms.patch_dms_vehiclesale(request: req)

unless res.dms_vehiclesale.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                               | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `request`                                                                                               | [Models::Operations::PatchDmsVehiclesaleRequest](../../models/operations/patchdmsvehiclesalerequest.md) | :heavy_check_mark:                                                                                      | The request object to use for the request.                                                              |

### Response

**[T.nilable(Models::Operations::PatchDmsVehiclesaleResponse)](../../models/operations/patchdmsvehiclesaleresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## remove_dms_appointment

Deletes the DmsAppointment identified by `id`.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="removeDmsAppointment" method="delete" path="/dms/{connection_id}/appointment/{id}" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)
res = s.dms.remove_dms_appointment(connection_id: '<id>', id: '<id>')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                                          | Required                                                                                                                                                                                                                                      | Description                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connection_id`                                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the connection                                                                                                                                                                                                                          |
| `id`                                                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                            | ID of the Appointment                                                                                                                                                                                                                         |
| `notify`                                                                                                                                                                                                                                      | *T.nilable(T::Boolean)*                                                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                            | Whether to notify the people or systems attached to this resource (e.g. a calendar event's attendees) about its deletion. Only applies where the integration supports it; ignored otherwise. When omitted, the integration's default applies. |

### Response

**[T.nilable(Models::Operations::RemoveDmsAppointmentResponse)](../../models/operations/removedmsappointmentresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_dms_appointment

Updates the DmsAppointment identified by `id`. Provide the unified DmsAppointment fields to change in the request body.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateDmsAppointment" method="put" path="/dms/{connection_id}/appointment/{id}" example="dms_appointment" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdateDmsAppointmentRequest.new(
  dms_appointment: Models::Shared::DmsAppointment.new(
    created_at: DateTime.iso8601('2023-10-16T02:56:45.127Z'),
    end_at: DateTime.iso8601('2026-05-24T11:53:05.296Z'),
    id: 'f9611524-8c38-419a-a155-3e0817d6353e',
    metadata: [],
    notes: 'Soluta conitor timidus confero.',
    number: 'A541909',
    services: [
      Models::Shared::DmsAppointmentService.new(
        id: 'ac25065e-084c-4ac1-b879-067cd99625de',
        name: 'Customer concern',
        pay_type: Models::Shared::PayType::WARRANTY,
        technician_user_ids: []
      ),
      Models::Shared::DmsAppointmentService.new(
        complaint: 'Check engine light on',
        id: '1a55f393-2dd8-4663-93d8-3ca8cb32b251',
        name: 'Customer concern',
        pay_type: Models::Shared::PayType::CUSTOMER,
        technician_user_ids: []
      ),
      Models::Shared::DmsAppointmentService.new(
        complaint: 'Due for service',
        id: '8f82a898-bf7d-45ae-86ef-cf84f2665049',
        name: 'Customer concern',
        pay_type: Models::Shared::PayType::CUSTOMER,
        technician_user_ids: []
      ),
    ],
    start_at: DateTime.iso8601('2026-05-24T04:53:05.296Z'),
    status: Models::Shared::DmsAppointmentStatus::CANCELLED,
    transport_type: Models::Shared::TransportType::LOANER,
    updated_at: DateTime.iso8601('2025-04-16T03:04:34.752Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.dms.update_dms_appointment(request: req)

unless res.dms_appointment.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                 | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                 | [Models::Operations::UpdateDmsAppointmentRequest](../../models/operations/updatedmsappointmentrequest.md) | :heavy_check_mark:                                                                                        | The request object to use for the request.                                                                |

### Response

**[T.nilable(Models::Operations::UpdateDmsAppointmentResponse)](../../models/operations/updatedmsappointmentresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_dms_opcode

Updates the DmsOpcode identified by `id`. Provide the unified DmsOpcode fields to change in the request body.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateDmsOpcode" method="put" path="/dms/{connection_id}/opcode/{id}" example="dms_opcode" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdateDmsOpcodeRequest.new(
  dms_opcode: Models::Shared::DmsOpcode.new(
    category: 'Electrical',
    code: '02AUS',
    created_at: DateTime.iso8601('2021-01-12T19:03:17.545Z'),
    currency: 'USD',
    description: 'Oil and filter change',
    estimated_hours: 3.2,
    flat_rate_hours: 3.5,
    id: '07737c45-2ce2-4368-8224-a27193af2ca9',
    is_active: true,
    labor_rate_amount: 216.0,
    metadata: [],
    oem_code: '05604A3',
    parts: [],
    pay_type: Models::Shared::DmsOpcodePayType::CUSTOMER,
    skill_code: 'A',
    type: Models::Shared::DmsOpcodeType::LABOR,
    updated_at: DateTime.iso8601('2021-11-06T09:38:44.583Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.dms.update_dms_opcode(request: req)

unless res.dms_opcode.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `request`                                                                                       | [Models::Operations::UpdateDmsOpcodeRequest](../../models/operations/updatedmsopcoderequest.md) | :heavy_check_mark:                                                                              | The request object to use for the request.                                                      |

### Response

**[T.nilable(Models::Operations::UpdateDmsOpcodeResponse)](../../models/operations/updatedmsopcoderesponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_dms_part

Updates the DmsPart identified by `id`. Provide the unified DmsPart fields to change in the request body.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateDmsPart" method="put" path="/dms/{connection_id}/part/{id}" example="dms_part" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdateDmsPartRequest.new(
  dms_part: Models::Shared::DmsPart.new(
    bin_locations: [
      'S18-6',
    ],
    category: 'Ignition',
    cost_amount: 25.26,
    created_at: DateTime.iso8601('2020-07-02T08:18:03.858Z'),
    currency: 'USD',
    description: 'Cabin filter',
    id: '394de525-e2dc-4575-880b-2a6237276a95',
    last_sold_at: DateTime.iso8601('2020-11-24T09:59:50.121Z'),
    list_price_amount: 39.61,
    manufacturer_code: 'TOY',
    max_stock_quantity: 21.0,
    metadata: [],
    min_stock_quantity: 3.0,
    pack_quantity: 1.0,
    part_number: '73992-IM3FI',
    quantity_available: 13.0,
    quantity_on_hand: 15.0,
    quantity_on_order: 14.0,
    source_code: '30',
    trade_price_amount: 29.05,
    updated_at: DateTime.iso8601('2023-12-03T20:42:02.376Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.dms.update_dms_part(request: req)

unless res.dms_part.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [Models::Operations::UpdateDmsPartRequest](../../models/operations/updatedmspartrequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[T.nilable(Models::Operations::UpdateDmsPartResponse)](../../models/operations/updatedmspartresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_dms_partsale

Updates the DmsPartsale identified by `id`. Provide the unified DmsPartsale fields to change in the request body.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateDmsPartsale" method="put" path="/dms/{connection_id}/partsale/{id}" example="dms_partsale" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdateDmsPartsaleRequest.new(
  dms_partsale: Models::Shared::DmsPartsale.new(
    cost_amount: 0.0,
    created_at: DateTime.iso8601('2023-05-22T03:39:30.335Z'),
    currency: 'USD',
    discount_amount: 0.0,
    freight_amount: 0.0,
    id: '9d6edf85-a489-4aca-94c2-0cb6a863f251',
    lines: [
      Models::Shared::DmsPartline.new(
        id: '140e6ac3-4119-4b31-ae62-b2c6dd6dc2d3',
        pay_type: Models::Shared::DmsPartlinePayType::CUSTOMER,
        quantity: 5.0,
        quantity_ordered: 5.0,
        total_amount: 491.45,
        unit_price_amount: 98.29
      ),
      Models::Shared::DmsPartline.new(
        id: '8d086b9f-48b0-42c8-add9-aa8cd7f711fa',
        pay_type: Models::Shared::DmsPartlinePayType::CUSTOMER,
        quantity: 2.0,
        quantity_ordered: 2.0,
        total_amount: 240.9,
        unit_price_amount: 120.45
      ),
      Models::Shared::DmsPartline.new(
        id: '65b2c59a-c9c2-42a7-8251-3827596a47ba',
        pay_type: Models::Shared::DmsPartlinePayType::CUSTOMER,
        quantity: 3.0,
        quantity_ordered: 3.0,
        total_amount: 249.54,
        unit_price_amount: 83.18
      ),
    ],
    metadata: [],
    number: 'P292867',
    pay_type: Models::Shared::DmsPartsalePayType::CUSTOMER,
    status: Models::Shared::DmsPartsaleStatus::VOIDED,
    subtotal_amount: 981.89,
    tax_amount: 68.73,
    total_amount: 1050.62,
    type: Models::Shared::DmsPartsaleType::SALE,
    updated_at: DateTime.iso8601('2026-05-05T01:05:53.196Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.dms.update_dms_partsale(request: req)

unless res.dms_partsale.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                           | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `request`                                                                                           | [Models::Operations::UpdateDmsPartsaleRequest](../../models/operations/updatedmspartsalerequest.md) | :heavy_check_mark:                                                                                  | The request object to use for the request.                                                          |

### Response

**[T.nilable(Models::Operations::UpdateDmsPartsaleResponse)](../../models/operations/updatedmspartsaleresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_dms_repairorder

Updates the DmsRepairorder identified by `id`. Provide the unified DmsRepairorder fields to change in the request body.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateDmsRepairorder" method="put" path="/dms/{connection_id}/repairorder/{id}" example="dms_repairorder" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdateDmsRepairorderRequest.new(
  dms_repairorder: Models::Shared::DmsRepairorder.new(
    balance_amount: 3193.86,
    completed_at: DateTime.iso8601('2026-12-03T15:13:21.696Z'),
    created_at: DateTime.iso8601('2022-10-25T15:50:48.007Z'),
    currency: 'USD',
    discount_amount: 0.0,
    estimate_amount: 3264.0,
    id: '03459a15-6b12-46e5-8e60-b99117769aa3',
    jobs: [
      Models::Shared::DmsRepairorderJob.new(
        actual_hours: 3.6,
        cause: 'Scheduled maintenance',
        complaint: 'Due for service',
        correction: 'Aufero cumque vicinus aptus assumenda quis aptus.',
        id: '69ecab7c-4864-4b86-bcfc-b94b8929bf24',
        labor_amount: 681.6,
        labors: [
          Models::Shared::DmsRepairorderLabor.new(
            id: '7b295e11-753d-4438-8501-f794cdf04091',
            pay_type: Models::Shared::DmsRepairorderLaborPayType::WARRANTY,
            rate_amount: 213.0,
            sold_hours: 3.2,
            technician_user_ids: [],
            total_amount: 681.6
          ),
        ],
        name: 'Customer concern',
        number: 'A',
        parts: [],
        parts_amount: 0.0,
        pay_type: Models::Shared::DmsRepairorderJobPayType::WARRANTY,
        sold_hours: 3.2,
        status: Models::Shared::DmsRepairorderJobStatus::COMPLETED,
        technician_user_ids: [],
        total_amount: 681.6
      ),
      Models::Shared::DmsRepairorderJob.new(
        actual_hours: 3.0,
        cause: 'Worn brake pads',
        complaint: 'Vibration at highway speed',
        correction: 'Somnus avaritia utroque vulnero ullam ancilla.',
        id: '2fd902c0-0bab-45da-9d7d-fbb597170dc0',
        labor_amount: 446.4,
        labors: [
          Models::Shared::DmsRepairorderLabor.new(
            id: '155e3cc2-7c34-4f6f-a838-43ad8efaa974',
            pay_type: Models::Shared::DmsRepairorderLaborPayType::WARRANTY,
            rate_amount: 144.0,
            sold_hours: 3.1,
            technician_user_ids: [],
            total_amount: 446.4
          ),
        ],
        name: 'Customer concern',
        number: 'B',
        parts: [
          Models::Shared::DmsPartline.new(
            id: '237ebae5-49b1-483c-8775-84e9e853816e',
            pay_type: Models::Shared::DmsPartlinePayType::WARRANTY,
            quantity: 4.0,
            quantity_ordered: 4.0,
            total_amount: 890.44,
            unit_price_amount: 222.61
          ),
          Models::Shared::DmsPartline.new(
            id: 'ae7e6d45-dc06-4633-9c70-c2c78d68b06f',
            pay_type: Models::Shared::DmsPartlinePayType::WARRANTY,
            quantity: 2.0,
            quantity_ordered: 2.0,
            total_amount: 216.18,
            unit_price_amount: 108.09
          ),
        ],
        parts_amount: 1106.6_200_000_000_001,
        pay_type: Models::Shared::DmsRepairorderJobPayType::WARRANTY,
        sold_hours: 3.1,
        status: Models::Shared::DmsRepairorderJobStatus::COMPLETED,
        technician_user_ids: [],
        total_amount: 1553.02
      ),
      Models::Shared::DmsRepairorderJob.new(
        actual_hours: 1.5,
        cause: 'Scheduled maintenance',
        complaint: 'Noise when braking',
        correction: 'Degero theca natus.',
        id: '98df4ee6-8e43-421a-9607-504f019ca8fa',
        labor_amount: 232.4,
        labors: [
          Models::Shared::DmsRepairorderLabor.new(
            id: '457c84ee-92af-49a5-8109-47d7e066209c',
            pay_type: Models::Shared::DmsRepairorderLaborPayType::CUSTOMER,
            rate_amount: 166.0,
            sold_hours: 1.4,
            technician_user_ids: [],
            total_amount: 232.4
          ),
        ],
        name: 'Customer concern',
        number: 'C',
        parts: [
          Models::Shared::DmsPartline.new(
            id: 'ec03331e-2dea-40b3-bf84-a6e0f939b293',
            pay_type: Models::Shared::DmsPartlinePayType::CUSTOMER,
            quantity: 1.0,
            quantity_ordered: 1.0,
            total_amount: 216.02,
            unit_price_amount: 216.02
          ),
          Models::Shared::DmsPartline.new(
            id: 'be6cde29-b19d-4f7b-85cb-63953de32d79',
            pay_type: Models::Shared::DmsPartlinePayType::CUSTOMER,
            quantity: 2.0,
            quantity_ordered: 2.0,
            total_amount: 358.16,
            unit_price_amount: 179.08
          ),
        ],
        parts_amount: 574.1_800_000_000_001,
        pay_type: Models::Shared::DmsRepairorderJobPayType::CUSTOMER,
        sold_hours: 1.4,
        status: Models::Shared::DmsRepairorderJobStatus::COMPLETED,
        technician_user_ids: [],
        total_amount: 806.58
      ),
    ],
    labor_amount: 1360.4,
    metadata: [],
    misc_amount: 35.0,
    number: '143398',
    odometer_in: 7776.0,
    odometer_out: 7776.0,
    odometer_unit: Models::Shared::DmsRepairorderOdometerUnit::MILES,
    opened_at: DateTime.iso8601('2025-02-19T13:49:25.525Z'),
    parts_amount: 1680.8_000_000_000_002,
    pay_type: Models::Shared::DmsRepairorderPayType::WARRANTY,
    promised_at: DateTime.iso8601('2025-02-20T21:49:25.525Z'),
    purchase_order_number: '182743',
    status: Models::Shared::DmsRepairorderStatus::COMPLETED,
    sublet_amount: 0.0,
    tag_number: '758',
    tax_amount: 117.66,
    technician_user_ids: [],
    total_amount: 3193.86,
    totals: [
      Models::Shared::DmsRepairorderTotal.new(
        discount_amount: 0.0,
        labor_amount: 232.4,
        parts_amount: 574.1_800_000_000_001,
        pay_type: Models::Shared::DmsRepairorderTotalPayType::CUSTOMER,
        sublet_amount: 0.0,
        total_amount: 806.58
      ),
      Models::Shared::DmsRepairorderTotal.new(
        discount_amount: 0.0,
        labor_amount: 1128.0,
        parts_amount: 1106.6_200_000_000_001,
        pay_type: Models::Shared::DmsRepairorderTotalPayType::WARRANTY,
        sublet_amount: 0.0,
        total_amount: 2234.62
      ),
    ],
    transport_type: Models::Shared::DmsRepairorderTransportType::LOANER,
    updated_at: DateTime.iso8601('2025-12-13T19:46:02.685Z')
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.dms.update_dms_repairorder(request: req)

unless res.dms_repairorder.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                 | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                 | [Models::Operations::UpdateDmsRepairorderRequest](../../models/operations/updatedmsrepairorderrequest.md) | :heavy_check_mark:                                                                                        | The request object to use for the request.                                                                |

### Response

**[T.nilable(Models::Operations::UpdateDmsRepairorderResponse)](../../models/operations/updatedmsrepairorderresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_dms_vehicle

Updates the DmsVehicle identified by `id`. Provide the unified DmsVehicle fields to change in the request body.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateDmsVehicle" method="put" path="/dms/{connection_id}/vehicle/{id}" example="dms_vehicle" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdateDmsVehicleRequest.new(
  dms_vehicle: Models::Shared::DmsVehicle.new(
    body_style: 'Pickup',
    condition: Models::Shared::Condition::NEW,
    cost_amount: 26_498.0,
    created_at: DateTime.iso8601('2021-02-03T08:01:58.559Z'),
    currency: 'USD',
    description: '2023 Citroën Silverado',
    exterior_color: 'lavender',
    fuel_type: Models::Shared::FuelType::ELECTRIC,
    id: 'e4eab5f1-6c72-42c1-b007-7480ddc353db',
    image_urls: [
      'https://picsum.photos/seed/tOUr5K/1358/1877',
    ],
    interior_color: 'Black',
    internet_price_amount: 29_526.0,
    is_active: true,
    is_certified: false,
    is_inventory: true,
    is_published: false,
    make: 'Citroën',
    metadata: [],
    model: 'Silverado',
    model_code: 'PMU8KI',
    msrp_amount: 33_100.0,
    odometer: 1.0,
    odometer_unit: Models::Shared::DmsVehicleOdometerUnit::MILES,
    options: [
      Models::Shared::DmsVehicleOption.new(
        code: 'SXE',
        cost_amount: 250.0,
        description: 'Tow package',
        price_amount: 1400.0,
        type: Models::Shared::DmsVehicleOptionType::DEALER
      ),
      Models::Shared::DmsVehicleOption.new(
        code: '458',
        cost_amount: 700.0,
        description: 'Tow package',
        price_amount: 600.0,
        type: Models::Shared::DmsVehicleOptionType::DEALER
      ),
    ],
    price_amount: 29_926.0,
    received_at: DateTime.iso8601('2021-02-03T08:01:58.559Z'),
    status: Models::Shared::DmsVehicleStatus::OTHER,
    stock_number: 'N24959',
    transmission: 'Manual',
    trim: 'Base',
    type: Models::Shared::DmsVehicleType::SUV,
    updated_at: DateTime.iso8601('2023-11-13T00:05:29.675Z'),
    vin: 'C29ZDU474DDR70955',
    warranty_expires_at: DateTime.iso8601('2022-03-28T09:10:09.889Z'),
    year: 2023.0
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.dms.update_dms_vehicle(request: req)

unless res.dms_vehicle.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [Models::Operations::UpdateDmsVehicleRequest](../../models/operations/updatedmsvehiclerequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[T.nilable(Models::Operations::UpdateDmsVehicleResponse)](../../models/operations/updatedmsvehicleresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |

## update_dms_vehiclesale

Updates the DmsVehiclesale identified by `id`. Provide the unified DmsVehiclesale fields to change in the request body.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateDmsVehiclesale" method="put" path="/dms/{connection_id}/vehiclesale/{id}" example="dms_vehiclesale" -->
```ruby
require 'unified_ruby_sdk'

Models = ::UnifiedRubySDK::Models
s = ::UnifiedRubySDK::UnifiedTo.new(
  security: Models::Shared::Security.new(
    jwt: '<YOUR_API_KEY_HERE>'
  )
)

req = Models::Operations::UpdateDmsVehiclesaleRequest.new(
  dms_vehiclesale: Models::Shared::DmsVehiclesale.new(
    back_gross_amount: 4565.0,
    created_at: DateTime.iso8601('2020-04-02T08:14:56.150Z'),
    currency: 'USD',
    down_payment_amount: 6700.0,
    fees: [
      Models::Shared::DmsVehiclesaleFee.new(
        cost_amount: 0.0,
        is_capitalized: true,
        name: 'Documentation fee',
        price_amount: 499.0
      ),
      Models::Shared::DmsVehiclesaleFee.new(
        is_capitalized: false,
        name: 'Title and registration',
        price_amount: 392.0
      ),
    ],
    finance: Models::Shared::PropertyDmsVehiclesaleFinance.new(
      financed_amount: 0.0,
      first_payment_at: DateTime.iso8601('2022-08-23T13:56:14.644Z'),
      interest_rate: 6.68,
      lender_name: 'Mueller, Yundt and Murray Financial',
      payment_amount: 339.0,
      payment_frequency: Models::Shared::PaymentFrequency::MONTHLY,
      term_months: 72.0
    ),
    finance_type: Models::Shared::FinanceType::FINANCE,
    id: 'b3ef23da-58ba-4c35-b5ac-83aff2d3281f',
    metadata: [],
    number: 'D84591',
    products: [
      Models::Shared::DmsVehiclesaleProduct.new(
        contract_number: 'B7JN10GVB7',
        cost_amount: 1320.0,
        name: 'Tire & Wheel',
        price_amount: 3300.0,
        provider: 'Renner and Sons',
        term_months: 60.0,
        type: Models::Shared::DmsVehiclesaleProductType::PROTECTION
      ),
      Models::Shared::DmsVehiclesaleProduct.new(
        contract_number: 'VIZU7K3VRU',
        cost_amount: 1115.0,
        deductible_amount: 100.0,
        name: 'Platinum Vehicle Service Contract',
        price_amount: 3700.0,
        provider: 'Frami, Wisozk and Gleichner',
        term_months: 72.0,
        type: Models::Shared::DmsVehiclesaleProductType::SERVICE_CONTRACT
      ),
    ],
    rebate_amount: 500.0,
    sold_at: DateTime.iso8601('2022-08-21T22:40:40.357Z'),
    source: 'Website',
    status: Models::Shared::DmsVehiclesaleStatus::SOLD,
    tax_amount: 0.0,
    taxes: [
      Models::Shared::DmsVehiclesaleTax.new(
        name: 'State sales tax',
        rate: 8.25,
        total_amount: 0.0
      ),
    ],
    total_amount: 7891.0,
    trade_ins: [],
    type: Models::Shared::DmsVehiclesaleType::RETAIL,
    updated_at: DateTime.iso8601('2025-05-02T00:29:42.785Z'),
    vehicles: []
  ),
  connection_id: '<id>',
  id: '<id>'
)
res = s.dms.update_dms_vehiclesale(request: req)

unless res.dms_vehiclesale.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                 | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                 | [Models::Operations::UpdateDmsVehiclesaleRequest](../../models/operations/updatedmsvehiclesalerequest.md) | :heavy_check_mark:                                                                                        | The request object to use for the request.                                                                |

### Response

**[T.nilable(Models::Operations::UpdateDmsVehiclesaleResponse)](../../models/operations/updatedmsvehiclesaleresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| Errors::APIError | 4XX, 5XX         | \*/\*            |