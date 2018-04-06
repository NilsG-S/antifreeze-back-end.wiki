# Notes

- All endpoints except for the one used to register a WebSocket are prefixed by `http://`
- The WebSocket endpoint is prefixed by `ws://`

# Auth

## Login

- Endpoint: `/rest/auth/login`
- Verb: POST
- Request:

```json
{
    "email": "example",
    "password": "example"
}
```

- Response:

Status 200 - Success

```json
{
    "token": "example"
}
```

Status 400 range - Failure

```json
{
    "message": "example"
}
```

- Token Claims
    - type: `device`
    - user_key: `example`
    - exp: `example`

# Device

## Create Device

- Endpoint: `/rest/device/create`
- Verb: POST
- Request:

```json
{
    "email": "example",
    "password": "example",
    "name": "example"
}
```

- Response:

Status 200 - Success

```json
{
    "token": "example"
}
```

Status 400 range - Failure

```json
{
    "message": "example"
}
```

- Token Claims
    - type: `device`
    - user_key: `example`
    - device_key: `example`

## Create Temp

- Endpoint: `/rest/device/temp`
- Verb: POST
- Authorization Header: `Bearer <token_string>`
- Token Type: Device
- Request:

```json
{
    "date": 1522893267,
    "temp": 0
}
```

Note: temperature is in C (int), date is Unix time (int64)

- Response:

Status 200 - Success

Status 400 range - Failure

```json
{
    "message": "example"
}
```

# User

## Create

- Endpoint: `/rest/user/create`
- Verb: POST
- Request:

```json
{
    "email": "example",
    "password": "example"
}
```

- Response:

Status 200 - Success

Status 400 range - Failure

```json
{
    "message": "example"
}
```

## Get Devices

- Endpoint: `/rest/user/devices`
- Verb: GET
- Authorization Header: `Bearer <token_string>`
- Token Type: User

- Response:

Status 200 - Success

```json
{
    "devices": [
        {
            "device_key": "example",
            "name": "example",
            "alarm": 1,
            "user_key": "example",
            "history": [
                {
                    "temp": 1,
                    "date": 1500000000
                }
            ]
        }
    ]
}
```

Status 400 range - Failure

```json
{
    "message": "example"
}
```

# WebSocket

## Connect

- Endpoint: `/ws`
- Verb: GET
- Example

```
new WebSocket("ws://<prod_ip_address>:8081/ws");
```
