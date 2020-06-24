Get a list of available games on the server.

## Request

```json
{
  "request": "list_game"
}
```


## Response

If success, return a list of available rooms.

```json
{
  "response": "list_game",
  "stat": "ok",
  "msg": {
    "games": [
      {"id": "agduc3NoYWZ0cgoLEgRHYW1lGAEM",
       "name": "\u5c0f\u670b\u53cb\u4e0b\u6a13\u68af"},
      {"id": "agduc3NoYWZ0cgsLEgRHYW1lGOFdDA",
       "name": "\u6e2c\u8a66\u7528"}
    ]
  }
}
```

If failed, return an error message. Notice: The error message is variable, do not depend on it.

```json
{
  "response": "list_game",
  "stat": "fail",
  "msg": "Failed to list games. Please try again later."
}
```