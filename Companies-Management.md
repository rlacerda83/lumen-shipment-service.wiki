### Parameters

Field            | Required | Type    | Description   
:----------------|:---------|:--------|:---------------------
code             | yes      | string  | Code
document1        | no       | string  | Identification 1
name             | yes      | string  | Name
document2        | no       | string  | Identification 2
address          | no       | string  | Address
city             | no       | string  | City
state            | no       | string  | State
postal_code      | no       | string  | Postal Code
country          | no       | string  | Country Code
min_volume       | no       | float   | Minimum volume for calculation
max_volume       | no       | float   | Maximum volume for calculation
status           | no       | integer | Status - 0 or 1
model_reference  | yes      | string  | Class that will be instantiated to calculate **1**
config           | no       | json    | Specific company settings **2**

**1** - This field should be informed the class path related to this company. Ex: The PostOffice company is filled with **\App\Services\Shipment\Shippers\PostOffice**. 

The base path for freight calculation file is in **\App\Services\Shipment\Shippers**.

**2** - Here should be informed general settings of the company. Ex: PostOffice config:
```json
{"url":"http:\/\/ws.correios.com.br\/calculador\/CalcPrecoPrazo.asmx?WSDL","company":"","password":"","postalCodeOrigin":"05346000","format":"1","ownHands":"5","deliveryNotification":"N"}
```

### API Methods

Request Type     | URL               | Description   
:----------------|:------------------|:--------------------------- 
GET              | api/carriers      | Returns all companies
GET              | api/carriers/id   | Returns the requested company
DELETE           | api/carriers/id   | Deletes the company
POST             | api/carriers      | Create new company based in the parameters tables
PUT              | api/carriers/id   | Update the requested company based in the parameters tables


[← Configuration](https://github.com/rlacerda83/lumen-shipment-service/wiki/Configuration) | [Company Services Management →](https://github.com/rlacerda83/lumen-shipment-service/wiki/Company Services Management)