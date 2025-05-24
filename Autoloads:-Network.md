This is where the real meat and potatoes of this plugin are. The Network autoload defines a ton of functions and variables for you to use, all of which will be listed here:
## Signals
- `network_type_changed(network_type)`: Emitted when the `active_network_type` variable changes. `network_type` is the new network type
- `player_connected(peer_id, player_info)`: Emitted when a new player connects to the local client. `peer_id` is the network id of the peer that just connected, and `player_info` is the... player info
- `player_disconnected(peer_id)`: Emitted when a player disconnects from the local client. `peer_id` is the network id of the peer that just disconnected
- `server_disconnected`: Emitted when the client is forcefully disconnected from the server
- `connection_fail`: Emitted when the local client fails to connect to the server
- `player_ready`: Emitted when a player has readied or unreadied
- `server_started`: Emitted when the server has been created
- `lobbies_fetched(lobbies)`: Emitted when the `list_lobbies` function has a response. `lobbies` is an `Array` containing all of the returned lobbies. For more information on how this works, see [Here](https://godotsteam.com/tutorials/lobbies/#get-lobby-lists)
## Enums
- `MultiplayerNetworkType`: These are all of the network types that can be used. By default, there is only `DISABLED` (networking will not be used), `ENET` (Enet networking will be used), and `STEAM` (Steam networking will be used), however it is possible to extend the functionality of this plugin to include more network types. You can read more about that [Here](https://github.com/Skeats/easy-peasy-multiplayer/wiki/Adding-New-Network-Types).
## Variables
- `active_network_type`: The currently active `MultiplayerNetworkType`
- `active_network`: You won't usually need this as a user of the plugin, but it can be used to check if there is a currently built network, as this contains a reference to a node that houses specific code for each network. Again, you can read more about that [Here](https://github.com/Skeats/easy-peasy-multiplayer/wiki/Adding-New-Network-Types).
- `player_info`: A `Dictionary` of all of the player information that is shared amongst clients when connecting. You can really add whatever you want here, taglines, ranks, as long as it's something that you're ok with only updating when you connect to a lobby.
- `room_size`: The number of clients that can connect to a lobby.
- `is_host`: Whether the local client is the host of a lobby.
- `connected_players`: A `Dictionary` containing the network ids of all connected clients as keys, and the `player_info` dictionaries as values.
- `players_ready`: An `Array` containing network ids of all the players that are ready
- `ip_address`: The ip address that the network should use to try and connect to a server. Used for Enet only by default.
- `steam_lobby_data`: The lobby data that a Steam lobby should be created with.
- `steam_lobby_id`: The lobby id of the Steam lobby that the network will use to connect. As a result, it is also an easy reference to the lobby id of the server the client is currently in.
## Functions
- `dev_set_network(network)`: This function was designed to be used with a [console plugin](https://github.com/Skeats/godot-devtools), it will set the current `active_network_type` to the type passed in `network`.
- `dev_host_lobby`: This function was designed to be used with a [console plugin](https://github.com/Skeats/godot-devtools), hosts a lobby using the currently selected `active_network_type`.
- `dev_join_lobby(connector)`: This function was designed to be used with a [console plugin](https://github.com/Skeats/godot-devtools), joins a lobby at the provided `connector`, which should be either an ip address or Steam lobby id.
- `dev_disconnect`: This function was designed to be used with a [console plugin](https://github.com/Skeats/godot-devtools), disconnects from a connected lobby, if any.
- `become_host(lobby_type)`: Creates a new server using the currently selected `active_network_type`. If the network type is `MultiplayerNetworkType.STEAM`, you can pass in a `Steam.LobbyType` enum into `lobby_type` to specify the visibility of the lobby.
- `join_as_client`: Joins a lobby as a client using either the `ip_address` or `steam_lobby_id`, depending on the current `active_network_type`.
- `disconnect_from_server`: Disconnects the current peer from any connected servers. A `MultiplayerNetworkType` can optionally be passed to set the network type to use after disconnecting, which can be useful for instances like going back to the lobby browser after leaving a server.
- `list_lobbies`: Lists any lobbies that the current `active_network_type` can find. NOTE: This function does nothing when using Enet as the network type, as there is no lobby system when using Enet. More information on lobby searching using Steam [Here](https://godotsteam.com/tutorials/lobbies/#get-lobby-lists).
## RPCs
- `ready_state(toggled_on)`: This rpc can be called on any client, and should be passed to the host to register that client's ready state. The local client's ready state should be passed into `toggled_on` so that the host knows what ready state the client is on. More information on RPCs [Here](https://github.com/Skeats/easy-peasy-multiplayer/wiki/RPCs).
- `propagate_ready_states(server_ready_states)`: This rpc should only be called on the host, sending the ready states to all of the players. More information on RPCs [Here](https://github.com/Skeats/easy-peasy-multiplayer/wiki/RPCs).
