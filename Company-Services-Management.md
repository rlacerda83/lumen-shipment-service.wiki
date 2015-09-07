### Parameters

Field            | Required | Type    | Description   
:----------------|:---------|:--------|:---------------------
code             | yes      | string  | Code
name             | yes      | string  | Name
description      | no       | string  | Service description
status           | yes      | integer | Status

### API Methods

Request Type     | URL                                | Description   
:----------------|:-----------------------------------|:--------------------------- 
GET              | api/carriers/idCarrier/services    | Returns the requested services company 
GET              | api/carriers/idCarrier/services/id | Returns the requested service company
DELETE           | api/carriers/idCarrier/services/id | Deletes the service company
POST             | api/carriers/idCarrier/services    | Create new service company based in the parameters tables
PUT              | api/carriers/idCarrier/services    | Update the requested service company based in the parameters tables


[← Companies Management](https://github.com/rlacerda83/lumen-shipment-service/wiki/Companies Management) | [Company Countries Management →](https://github.com/rlacerda83/lumen-shipment-service/wiki/Company Countries Management)