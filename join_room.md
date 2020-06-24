Join a room.

## Request

```json
{
  "request": "join_room",
  "arg": {"room": "agdjdWZvbmpzcgsLEgRGb250GNwFDA"}
}
```

### Arguments

* **room** (Required) -- Room ID.


## Response

If success, return a room ID.

```json
{
  "response": "join_room",
  "stat": "ok",
  "msg": {"room": "agdjdWZvbmpzcgsLEgRGb250GNwFDA"}
}
```

If failed. Notice: The error message is variable, do not depend on it.

```json
{
  "response": "join_room",
  "stat": "fail",
  "msg": "Sorry, room capacity is exceeded."
}
```