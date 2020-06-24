Get a list of players in the specified room.

## Request

```json
{
  "request": "list_player",
  "arg": {
    "room": "agdjdWZvbmpzcgsLEgRGb250GNwFDA"
  }
}
```

### Arguments

* **room** -- Room ID. If this field is omitted, the player current joined room would be used.


## Response

If success, return a list of players in the specified room.

```json
{
  "response": "list_player",
  "stat": "ok",
  "msg": {
    "players": [
      {"id": "john_doe@gmail.com",
       "is_ready": 1},
      {"id": "jane_doe@gmail.com",
       "is_ready": 0}
    ]
  }
}
```

If failed, return an error message. Notice: The error message is variable, do not depend on it.

```json
{
  "response": "list_player",
  "stat": "fail",
  "msg": "The given room is not existed."
}
```