Create a new room.

## Request

```json
{
  "request": "create_room",
  "arg": {
    "name": "Xiao Peng You Xia Lou Ti",
    "capacity": 2,
    "game": {
      "id": "agduc3NoYWZ0cgoLEgRHYW1lGAEM",
      "map_size": [20, 200]
    }
  }
}
```

### Arguments

* **name** (Required) -- Room name
* **capacity** (Required) -- Max number of players in the room
* **game** (Required)
  * **id** (Required) -- Game ID
  * In the above sample, **game** has **difficulty** and **map_size** attributes. They are game-specific arguments. Every game can have different game-specific arguments.


## Response

If success, return a room id.

```json
{
  "response": "create_room",
  "stat": "ok",
  "msg": {
    "room": "agdjdWZvbmpzcgsLEgRGb250GNwFDA"
  }
}
```

If failed. Notice: The error message is variable, do not depend on it.

```json
{
  "response": "create_room",
  "stat": "fail",
  "msg": "Failed to create this room. Please try again later."
}
```