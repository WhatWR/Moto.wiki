# OverView

***
This is an API specification for usage in a motocycle warehouse that allows users to access information about motocycle who buy and general information

## Common Components

### Common Request Header
```
content-type: application/json
```

### Status Code
| Status Code | Description  |
|---|---|
| 200 OK | Request Successful. |
| 201 (Created) | Request successful and new resource was created.. |
| 400 Bad Request | There is an error in your Request. |
| 401 Unauthorized | Access token is invalid or not specified. |
| 403 Forbidden | The user with the associated access token does not have access to the resource. |
| 404 Not Found | Unable to get the data. |
| 500 Internal Server Error | Unable to process your request due to an internal server error. |

	
## Moto API

* Request: GET /api/Moto
* Header: 
```
content-type: application/json
```

* Response: status code 200
* Body
```
{
  "Moto": [
    {
      "id": 101,
      "model": "Royal Enfield Classic 350",
      "price": 175000,
      "year_of_purchase": 2019,
      "KM_ride": 350,
      "buyer_id": 1,
    },
    {
      "id": 102,
      "model": "Honda Dio",
      "price": 45000,
      "year_of_purchase": 2017,
      "KM_ride": 5650,
      "buyer_id": 2,
    },
    ...
    ]
}
```

* Example Response:
```
{ 
  "Moto": [
    {
      "id": Integer,
      "model": String,
      "price": Integer,
      "year_of_purchase": Integer,
      "KM_ride": Integer,
      "buyer_id": Integer    
     }
  ]
}
```

### Get Character by id

* Request: ```GET /api/Moto/id/{id}```
* Parameter: id (integer): identifier number of Moto.
* Response: status code 200
* Body

```
{
  "Moto": [
    {
      "id": 101,
      "model": "Royal Enfield Classic 350",
      "price": 175000,
      "year_of_purchase": 2019,
      "KM_ride": 350,
      "buyer_id": 1,
    }]
}

```
* Example Response:
```
{ 
  "Moto": [
    {
      "id": Integer,
      "model": String,
      "price": Integer,
      "year_of_purchase": Integer,
      "KM_ride": Integer,
      "buyer_id": Integer    
     }
  ]
}
```

### Get Character by model

* Request: ```GET /api/Moto/model/{model}```
* Parameter: model (string): model of Moto.
* Response: status code 200
* Body

```
{
  "Moto": [
    {
      "id": 101,
      "model": "Royal Enfield Classic 350",
      "price": 175000,
      "year_of_purchase": 2019,
      "KM_ride": 350,
      "buyer_id": 1,
    }]
}

```
* Example Response:
```
{ 
  "Moto": [
    {
      "id": Integer,
      "model": String,
      "price": Integer,
      "year_of_purchase": Integer,
      "KM_ride": Integer,
      "buyer_id": Integer    
     }
  ]
}
```
### Add Character

* Request: ```POST /api/Moto/moto```
* Parameter: 
```
id (Integer): identifier id of moto.
model (String): identifier model of moto.
price (Integer): price of moto.
year_of_purchase (Integer): year of purchase of moto.
KM_ride (Integer) : km of ride of moto
buyer_id (Integer) : buyer id of moto
```
* Response: status code 201
* Body
```
{"message": "Added success."}
```
* Example Response:
```
{"message": "String"}
```

### Update Character info

* Request: ```PUT /api/moto/moto```
* Parameter: 
```
iid (Integer): identifier id of moto.
model (String): identifier model of moto.
price (Integer): price of moto.
year_of_purchase (Integer): year of purchase of moto.
KM_ride (Integer) : km of ride of moto.
buyer_id (Integer) : buyer id of moto.
```
* Response: status code 201
* Body
```
{"message": "Updated character name success."}
```
* Example Response:
```
{"message": "String"}
```

### Delete Character

* Request: ```DELETE /api/moto/id/{id}```
* Parameter: 
```
id (Integer): identifier id of moto.
```
* Response: status code 201
* Body
```
{"message": "Delete success."}
```
* Example Response:
```
{"message": "String"}
```
