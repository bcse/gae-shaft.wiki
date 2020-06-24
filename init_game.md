Initialize current game.

## Request

```json
{
  "request": "init_game"
}
```


## Response

If success, return game-specified init data.

```json
{
  "response": "init_game",
  "stat": "ok",
  "msg": {
    "map": {
      "plain": [[5,2], [7,5], ...],
      "thorn": [[6,4], [6,10], ...],
      "flip": [[4,7], [10,6], ...]
    },
    "map_size": [20, 200]
  }
}
```

If failed, return an error message. Notice: The error message is variable, do not depend on it.

```json
{
  "response": "init_game",
  "stat": "fail",
  "msg": "Stolen base is bad, very bad!"
}
```