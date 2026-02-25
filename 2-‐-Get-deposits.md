This endpoint return the pending deposits associated to user DNI.

### Endpoint
|Method|URL|
|:---: |:--- |
|GET|https://domain.com/api/v1.0/external/transactions/deposits|

### Headers
|Name|Type|Required|Default|Description|
|:--- |:---: |:---: |:--- |:--- |
|Accept|string|Yes|application/json|Content type header. The default value should not be modified.|
|Authorization|string|Yes|Bearer {token}|Token received in the authentication method.|

### Parameters
|Name|Type|Required|Description|
|:--- |:---: |:---: |:---|
|document|string|Yes|User document.|


### Request example

``` curlrc
curl --location 'https://domain.com/api/v1.0/external/transactions/deposits?document=123456789' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer 1|naWUbVVHhva9XC1cmNegnTB95u7mo7daqNWsJC6oedb48bca'
```

### Correct response

This response is returned when the credentials are correct and request was processed successfully.

``` json
{
    "code": 200,
    "status": "OK",
    "data": {
        "user": {
            "id": 1,
            "name": "John Doe",
            "phone": "123456789",
            "document": "123456789",
            "email": "john@nannoxtech.com"
        },
        "data": [
            {
                "id": 1,
                "amount": 10000,
                "currency": "PYG",
                "created_at": "2025-01-01T10:03:00Z"
            }
        ]
    }
}
```

### User not found

This response is returned when the user is not found

``` json
{
    "code": 404,
    "status": "ERROR",
    "message": "User not found",
    "error": "The document is incorrect or user not registered"
}
```

### Wallet not found

This response is returned when the user does not have a wallet in the sent currency.

``` json
{
    "code": 404,
    "status": "ERROR",
    "message": "Wallet not found",
    "error": "The user does not have wallets in the PYG currency"
}
```

### Required parameters

This response is returned when one or more required parameters are not sent.

``` json
{
    "code": 400,
    "status": "ERROR",
    "message": "The given data was invalid",
    "error": {
        "document": [
            "The document field is required"
        ]
    }
}
```

### Internal error

This response is returned when an unexpected error occurred within the API that prevents its correct execution.

``` json
{
    "code": 500,
    "status": "FAILED",
    "message": "Internal Server Error",
    "error": "Could not load/save data"
}
```