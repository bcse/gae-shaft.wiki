# API Documentation

Shaft is a XMPP bot on Google App Engine as a game server. Game client contact with server in JSON via XMPP.


## Notice on JSON Format

1. Use double quotes to wrap your string. No single quotes.
2. Unicode characters should be properly encoded.


## API Methods

### Room

* [[create_room]]: Create a new room
* [[list_room]]: Get a list of available rooms
* [[list_player]]: Get a list of players in the specified room

### Player

* [[join_room]]: Join a room
* [[leave_room]]: Leave from current joined room
* [[ready_game]]: Set current player’s ready state as ready to start
* [[update_status]]: Update current player’s game-specific data, maybe including health, position, etc. Depends on the game.

### Game

* [[list_game]]: Get a list of available games on the server
* [[init_game]]: Initialize current game
* [[end_game]]: Notify server that current game is end

### Reserved

* [[unknown]]: When client call an unknown API, we return this error