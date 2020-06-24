Notify server that current game is end.

## Request

```json
{
  "request": "end_game",
  "arg": {"broadcast": 1}
}
```

### Arguments

* **broadcast** -- If broadcast = 1, Broadcast the results to every player in the room.


## Response

If success, return a room ID.

Note: Game ID does not identify a game, it identify a game title, so we return the room ID here. The room would not close immediately after game ended, players still may communicate in the room. The room would be auto-closed after the last player leaved.

```json
{
  "response": "end_game",
  "stat": "ok",
  "msg": {"room": "agdjdWZvbmpzcgsLEgRGb250GNwFDA"}
}
```

If failed. Notice: The error message is variable, do not depend on it.

```json
{
  "response": "end_game",
  "stat": "fail",
  "msg": "You are not able to end the game."
}
```