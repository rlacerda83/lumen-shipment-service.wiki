### Parameters

Field          | Required | Type   | Description   
:--------------|:---------|:-------|:---------------------
to_zip         | yes      | string | Recipient's zip code
to_name        | no       | string | Recipient's name
to_address     | no       | string | Recipient's adrress
to_city        | no       | string | Recipient's city
to_state       | no       | string | Recipient's state
to_country     | yes      | string | Recipient's country code
from_zip       | yes      | string | Sender's postal code
from_name      | no       | string | Sender's name
from_address   | no       | string | Sender's adrress
from_city      | no       | string | Sender's city
from_state     | no       | string | Sender's state
from_country   | no       | string | Sender's country code
parcel_weight  | no       | float  | Parcel weight
parcel_height  | no       | float  | Parcel height
parcel_length  | yes      | float  | Parcel length
parcel_width   | yes      | float  | Parcel width

### API Method

Request Type | URL             | Description   
:------------|:----------------|:--------------------------- 
GET          | carriers/rates  | Return shipping rates for all companies served by the recipient country.


[← Countries Management](https://github.com/rlacerda83/lumen-shipment-service/wiki/Countries-Management) | [Making Requests To API →](https://github.com/rlacerda83/lumen-shipment-service/wiki/Making Requests To API)