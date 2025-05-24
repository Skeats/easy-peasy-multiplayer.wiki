This is where the real meat and potatoes of this plugin are. The Network autoload defines a ton of functions and variables for you to use, all of which will be listed here:
#### Signals
- `network_type_changed(network_type)`: Emitted when the `active_network_type` variable changes. `network_type` is the new network type
- `player_connected(peer_id, player_info)`: Emitted when a new player connects to the local client. `peer_id` is the network id of the peer that just connected, and `player_info` is the... player info
- `player_disconnected(peer_id)`: Emitted when a player disconnects from the local client. `peer_id` is the network id of the peer that just disconnected
- `server_disconnected`: Emitted when the client is forcefully disconnected from the server
- `connection_fail`: Emitted when the local client fails to connect to the server
- `player_ready`: Emitted when a player has readied or unreadied
- `server_started`: Emitted when the server has been created
- `lobbies_fetched(lobbies)`: Emitted when the `list_lobbies` function has a response. `lobbies` is an `Array` containing all of the returned lobbies. For more information on how this works, see [Here](https://godotsteam.com/tutorials/lobbies/#get-lobby-lists)
#### Enum (because there's only 1)
- `MultiplayerNetworkType`: These are all of the network types that can be used. By default, there is only `DISABLED` (networking will not be used), `ENET` (Enet networking will be used), and `STEAM` (Steam networking will be used), however it is possible to extend the functionality of this plugin to include more network types. You can read more about that [Below]().
#### Variables
- `active_network_type`: The currently active `MultiplayerNetworkType`
- `active_network`: You won't really use this as a user of the plugin, but this contains a reference to a node that houses specific code for each network. Again, you can read more about that [Below]().
- `player_info`: A `Dictionary` of all of the player information that is shared amongst clients when connecting. You can really add whatever you want here, taglines, ranks, as long as it's something that you're ok with only updating when you connect to a lobby.
- `room_size`: The number of clients that can connect to a lobby.
- `is_host`: Whether the local client is the host of a lobby.
- `connected_players`: A `Dictionary` containing the network ids of all connected clients as keys, and the `player_info` dictionaries as values.
- `players_ready`: An `Array` containing network ids of all the players that are ready
- `ip_address`: The ip address that the network should use to try and connect to a server. Used for Enet only by default.
- `steam_lobby_data`: The lobby data that a Steam lobby should be created with.
- `steam_lobby_id`: The lobby id of the Steam lobby that the network will use to connect. As a result, it is also an easy reference to the lobby id of the server the client is currently in.