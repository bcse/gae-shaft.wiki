Leave from current joined room.

## Request

```json
{
  "request": "leave_room",
  "arg": {
    "broadcast": 1
  }
}
```

### Arguments

* **broadcast** -- If broadcast = 1, Broadcast the results to every player in the room.


## Response

If success.

```json
{
  "response": "leave_room",
  "stat": "ok",
  "msg": {
    "player": "john_doe@gmail.com",
    "room": "agdjdWZvbmpzcgsLEgRGb250GNwFDA"
  }
}
```

If failed. Notice: The error message is variable, do not depend on it.

```json
{
  "response": "leave_room",
  "stat": "fail",
  "msg": "The given room is not existed."
}
```