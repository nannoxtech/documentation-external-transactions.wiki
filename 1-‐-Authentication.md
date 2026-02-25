This endpoint allows you to obtain a token to use the API. These tokens should not be stored, they will have an expiration of 15 minutes.

### Endpoint
|Method|URL|
|:---: |:--- |
|POST|https://domain.com/api/v1.0/external/transactions/auth|

### Headers
|Name|Type|Required|Default|Description|
|:--- |:---: |:---: |:--- |:--- |
|Accept|string|Yes|application/json|Content type header. The default value should not be modified.|

### Parameters
|Name|Type|Required|Description|
|:--- |:---: |:---: |:---|
|username|string|Yes|Username used to login.|
|password|string|Yes|User password.|

### Request example

``` curlrc
curl --location 'https://domain.com/api/v1.0/external/transactions/auth' \
    --header 'Accept: application/json' \
    --form 'username="test"' \
    --form 'password=""'
```

### Correct response

This response is returned when the credentials are correct.

``` json
{
    "code": 200,
    "status": "OK",
    "data": {
        "token": "1|naWUbVVHhva9XC1cmNegnTB95u7mo7daqNWsJC6oedb48bca"
    }
}
```

### Invalid credentials

This response is returned when the credentials are invalid.

``` json
{
    "code": 403,
    "status": "ERROR",
    "data": {
        "title": "Forbidden",
        "message": "Invalid credentials"
    }
}
```

### Required parameters

This response is returned when one or more required parameters are not sent.

``` json
{
    "code": 403,
    "status": "ERROR",
    "message": "The given data was invalid",
    "errors": {
        "username": [
            "The username field is required"
        ],
        "password": [
            "The password field is required"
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
    "data": {
        "title": "Internal Server Error",
        "message": "Could not load/save data"
    }
}
```