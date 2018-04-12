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

## Get Temps

- Endpoint: `/rest/device/temp/:device_key`
- Verb: GET
- Authorization Header: `Bearer <token_string>`
- Token Type: User

Note: use the device key retrieved by Get Devices

- Response:

Status 200 - Success

```json
{
    "temps": [
        {
            "temp": 10,
            "date": 1500000000
        }
    ]
}
```

Date is in Unix time by seconds. JavaScript usually operates off of milliseconds. So you'll have to convert.

Status 400 range - Failure

```json
{
    "message": "example"
}
```

## Update Alarm

- Endpoint: `/rest/device/alarm`
- Verb: PUT
- Authorization Header: `Bearer <token_string>`
- Token Type: User
- Request:

```json
{
    "device_key": "example",
    "alarm": null
}
```

Note: Alarm is an integer or null.
 Setting null effectively deletes the alarm.
 This endpoint pushes the updated alarm to other users via WebSocket.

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
            "alarm": 1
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
- Example:

```
new WebSocket("ws://<prod_ip_address>:8081/ws");
```

## Auth

- Type: WebSocket send
- Example:

```
ws.send("${token_string}")
```

- Response:

Success

```json
{
    "sub": "/auth",
    "op": 5
}
```

Failure

```json
{
    "sub": "/auth",
    "op": 4,
    "message": "example"
}
```

Notes: Okay, so this isn't going to work the same way as HTTP GET/PUT/POST/DELETE.
 When you send the token string you won't get a response explicitly matched to the send.
 What you will get (eventually) is a stringified JSON object as defined above.
 What you need to do is get that JSON object and extract `sub` and `op`.
 Together, these tell you what the message is about, in this case authentication, and the status (4 means error, 5 means success).
 You should have a handler for all WebSocket messages that can map these two factors to specific responses.
 So, when you get an auth success response, you know you will be getting WebSocket messages.
 My advice would be to follow a workflow such as this:

1. Connect to WebSocket immediately on app start (unauthorized)
2. At some point, the user logs in
3. Once you get the token response from logging in, send it to WebSocket auth
4. Once you get a success response from WebSocket auth, get all of the users devices
5. Populate the devices portion of the app
6. Update the current temperature for each device as you receive new temperatures via WebSocket

## Device

### Add Device

- Type: WebSocket receive
- Content:

```json
{
    "sub": "/device",
    "op": 1,
    "device_key": "example",
    "name": "example",
    "alarm": null
}
```

### Temp

- Type: WebSocket receive
- Content:

```json
{
    "sub": "/device/temp",
    "op": 1,
    "device_key": "example",
    "temp": 1,
    "date": 1500000000
}
```

Notes: My suggestion is to use the device key to update a select device with the new temperature.
 This would be easiest if you're storing the device in Redux, in a map from device key to device.
 See ImmutableJS for the best way to do this.

### Alarm

- Type: WebSocket receive
- Content:

```json
{
    "sub": "/device/alarm",
    "op": 3,
    "device_key": "example",
    "alarm": null
}
```
