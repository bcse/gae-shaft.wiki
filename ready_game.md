Set current player’s ready state as ready to start.

## Request

```json
{
  "request": "ready_game",
  "arg": {
    "is_ready": 1,
    "broadcast": 1
  }
}
```

### Arguments

* **is_ready** (Required) -- If is_ready = 1, means current player is ready to start game anytime.
* **broadcast** -- If broadcast = 1, Broadcast the results to every player in the room.


## Response

If success.

```json
{
  "response": "ready_game",
  "stat": "ok",
  "msg": {
    "player": "john_doe@gmail.com",
    "is_ready": 1
  }
}
```

If failed, return an error message. Notice: The error message is variable, do not depend on it.

```json
{
  "response": "ready_game",
  "stat": "fail",
  "msg": "Failed to set your ready state. Please try again later."
}
```