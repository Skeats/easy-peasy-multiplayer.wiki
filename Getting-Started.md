After installing, you're going to need some kind of UI to allow for connecting to multiplayer networks. If you want a ready-made scene that you can drag and drop into your project, you can find that [Here](https://github.com/Skeats/easy-peasy-multiplayer/tree/main/prefabs/ui/network_ui). If you would like to learn how to make your own UI (Which I would recommend doing, as it also teaches you how to use the plugin), then continue reading.

# Making a network UI

## Network Selection

### UI

This section is where you will choose whether or not you want to use Enet or Steam (or any other network you want to add functionality for). All you really need buttons for each network type, but having a label to explain what they are for can also be helpful.

![image](https://github.com/user-attachments/assets/9ec3a196-2255-4bcc-98bb-4ccc58bd1922)

### Code

The Enet button simply sets the network type to Enet using `Network.set_network_type`, disables the network section, and enables the Enet section.

```gd
func _on_enet_pressed() -> void:
	Network.set_network_type(NetworkEnet)
	network_tab.visible = false
	enet_connect_tab.visible = true
```

The steam button is slightly more complicated, since we need to look for Steam lobbies as well. Before the call to `Network.active_network.list_lobbies`, you can add specific [functions](https://godotsteam.com/tutorials/lobbies/#get-lobby-lists) provided by the GodotSteam API that allows you to filter the contents of your lobby search.
> [!NOTE]
> By default, the plugin only has one filter applied which limits the search to lobbies that have a name that's the same as in `NetworkSteam.lobby_info`. This filter is only applied when your appID is set to 480 (spacewar) to filter out lobbies that don't apply to your game, since there are a lot of people using 480 for development or... other purposes, and you don't want to see the hundreds of lobbies that aren't related to your game. It is recommended that you change the `name` property in `NetworkSteam.lobby_info` to make sure you only get entries relating to YOUR game.

```gd
func _on_steam_pressed() -> void:
	Network.set_network_type(NetworkSteam)
	network_tab.visible = false
	steam_lobby_browser.visible = true
	for child in steam_lobby_list.get_children():
		child.queue_free()
	Network.active_network.list_lobbies()
```

I am also clearing all of the children of the Steam lobby list to make sure that any lobbies from previous browsing don't end up here. This will make more sense in the Steam section, so for now you can just comment the last 3 lines out to avoid the editor giving you any errors.

## General Functions

Before we continue talking about the Enet section, I just want to talk about a couple callback functions that are used in multiple places, because the code for each of them is generic enough that it can be used more than once. <br>

Firstly there is the callback function for when a "host" button is pressed. The only actual networking-related code you have to call here is `Network.active_network.become_host()` as behind the scenes it will call a different function for each network type. Keep in mind if you want to specify a custom port for Enet, or a different LobbyType for Steam, then you will need different functions for each implementation.

```gd
func _on_host_pressed() -> void:
	Network.active_network.become_host()
	steam_lobby_browser.visible = false
	enet_connect_tab.visible = false
	lobby_tab.visible = true
```
I am also just disabling all of the connection tabs and enabling the lobby info tab for this project, but if you have a main menu and a game scene this is where you would change the active scene to your game scene.<br>

The other callback function that is used in multiple places is the function to return to the network connection screen. For this project, this is used in the Enet screen, the Steam screen, AND the lobby info screen. Again, the only networking-related code is `Network.disconnect_from_server(NetworkDisabled)`, the rest of it should be whatever code you need to go back to your lobby screen.
```gd
func _on_back_to_main_pressed() -> void:
	Network.disconnect_from_server()

	# Set the main network tab as the only visible tab
	network_tab.visible = true
	enet_connect_tab.visible = false
	steam_lobby_browser.visible = false
	lobby_tab.visible = false
```

## Connecting via Enet

### UI

For Enet connections, you only need 4 nodes:
- A LineEdit for entering an IP address/port
- A join button
- A Host button
- A Back button

Although you may also add more things, like a LineEdit for inputting a custom display name, or changing the lobby size (default: 4).

![image](https://github.com/user-attachments/assets/31fb028f-b51f-49f7-98b2-e93b420b6803)

If you were wondering what these tabs look like:

![image](https://github.com/user-attachments/assets/82746b3d-910a-4932-98f1-f73a601776ea)
![image](https://github.com/user-attachments/assets/b63b2e0e-5a00-414b-95c7-a72febf6eaea)

(They aren't exactly made to look pretty :P)<br>

### Code

As far as callback functions for Enet, we have already handled the back and host buttons, so all we need is one for joining. I also opted to attach a signal from the LineEdit for when the text is submitted, but the functionality for both functions are the same.

```gd
## IP LineEdit
func _on_ip_text_submitted(new_text: String) -> void:
	if new_text:
		Network.active_network.join_as_client(new_text)
	else:
		Network.active_network.join_as_client()

	enet_connect_tab.visible = false
	lobby_tab.visible = true

## Join Button
func _on_join_enet_pressed() -> void:
	_on_ip_text_submitted(ip.text)
```
All you need to do to connect to a server is call `Network.active_network.join_as_client` with the ip address you want to connect to passed as an argument, again optionally changing the scene to your main game scene if you have one.

## Connecting via Steam

Connecting via Steam is probably the hardest part of this whole process, which isn't really saying much.<br>

### UI

For the UI portion of the tab, all we need is a VBoxContainer that will hold all of the lobbies we found, a button to host, and a back button. We don't need a join button as we will be making the lobbies themselves the buttons.

![image](https://github.com/user-attachments/assets/4ef5be2c-6e93-45b6-a6ab-9143d0482cf5)
![image](https://github.com/user-attachments/assets/77f3c85e-6115-472c-a811-cfa7d03478c7)

I included a Label underneath SteamLobbyList as an example for the formatting of the lobby row, it doesn't matter if it stays there because SteamLobbyList gets cleared every time we open this UI.

### Code

If you recall from the Network Selection section, we called `Network.active_network.list_lobbies` at the end of our Steam button's callback function. In order to access the lobbies that were found from that, we need to connect a function to the `Network.lobbies_fetched` signal, like this:
```gd
Network.lobbies_fetched.connect(create_steam_lobby_list) # Put the name of your function here if you are writing this yourself
```
Just put that in the _ready function of your network ui script and you'll be ready to actually list out the lobbies.<br>

The signal we just attached gives us an array containing the lobbies that the Network returned. We can't access the data we want quite like you would expect, which I imagine is a limitation of the GodotSteam plugin, but the workaround is still fairly easy.<br>

To access the name of a lobby, we need to call the function `Steam.getLobbyData`, passing in the lobby object from the array we obtained, and a string "name" (This can also be used to access other properties about a Steam lobby, which are set through `NetworkSteam.lobby_data`).
```gd
var lobby_name: String = Steam.getLobbyData(lobby, "name") # lobby is the lobby_id of the lobby we are creating this button for
```

To get the player count of the server, we can do something similar with the `Steam.getNumLobbyMembers` function.
```gd
var lobby_num_members: int = Steam.getNumLobbyMembers(lobby)
```

Next, we need to actually create rows for each lobby, and we are going to do that by creating a Button and putting all of the lobby info inside it's text property.
```gd
var button := Button.new()
button.text = "Lobby Name: %s | Players: %s/4" % [lobby_name, lobby_num_members]
```

And finally, we just need to connect the `pressed` signal on the button so that it will actually connect the client when it's pressed.
```gd
button.pressed.connect(func():
                        # I just used a lambda function for the Callable because i'm lazy and it was only one line of code.
			Network.active_network.join_as_client(lobby)
		)
```
The connection method is almost identical to Enet, only using the lobby id we got from our array instead of an ip address. Again, here is where you would add code to switch to your main game scene if you have different menu and game scenes.

```gd
# This is the full function for creating the steam lobby items
func create_steam_lobby_list(lobbies: Array) -> void:
	for lobby in lobbies:
		var lobby_name: String = Steam.getLobbyData(lobby, "name")
		var lobby_num_members: int = Steam.getNumLobbyMembers(lobby)

		var button := Button.new()
		button.text = "Lobby Name: %s | Players: %s/4" % [lobby_name, lobby_num_members]
		button.pressed.connect(func():
			Network.active_network.join_as_client(lobby)
		)
		steam_lobby_list.add_child(button)
```

Once you have done all that, all of the logic for choosing a network and connecting to a lobby is complete!<br>

> **NOTE:** A tip for testing multiplayer in Godot is going to `Debug > Customize run instances`, enabling `Enable Multiple Instances` and typing the number of instances you want to create. This will allow you to test connecting clients together using Enet.<br> 
> Unfortunately, due to how Steam works, you can't test Steam networking on the same device, but the functionality is nearly identical across both of them, so generally if it works for Enet, it will probably work for Steam too.

## Lobby Info and Disconnecting

Now that you have successfully connected to a server, the only problem is that you cant really see that you have connected... or disconnect...<br>

This is where having a lobby info tab comes in handy.

### UI

For the UI, I like to add a couple of helpful labels, one for the client network id, one for the lobby id/ip address of the currently connected lobby, and one for the connected players. When making a more fleshed out lobby screen, you may want to add something to track what players are ready, whether the game is in progress, or the Steam avatars of all the connected players, just as examples.

![image](https://github.com/user-attachments/assets/491f9879-023a-41c0-a1b9-e6bc5a0e1133)

There is also obviously a disconnect button so that you can... well, yknow.

### Code

You only need one function that is connected to a few signals to update the UI elements, since the disconnect button can use the back function we made earlier.
> NOTE: If you have separate main menu and game scenes, you will need to make another function for disconnecting, as you are going to want to return to the main menu screen when you disconnect.

Back inside our ready function, we need to add connections from `Network.player_connected`, `Network.player_disconnected`, and `Network.server_disconnected`, although that last one should be connected to the same function as your disconnect button.

![image](https://github.com/user-attachments/assets/70d991f2-5002-4305-b9b9-690639d37a4a)

(This is the full _ready function for my UI, I also added a call to our back function just to reset the UI, in case I fiddle with it and forget to set it back to the network connection screen.)<br>

For our `_update_lobby_info` function that we just connected, it's going to have some arguments from the signals, but we aren't going to use them, so we can just prefix them with an underscore to tell Godot not to worry about them.

```gd
func _update_lobby_info(_peer_id: int, _player_info: Dictionary) -> void:
```

Next, to show the client's network id, we just need to call `multiplayer.get_unique_id`. `multiplayer` is a built in godot class for interfacing with the MultiplayerAPI.

```gd
network_id.text = "Network ID: %s" % multiplayer.get_unique_id()
```

To show the lobby id, we can just use the `connector` property from NetworkType, since it will contain whatever data is needed to connect to the server.

```gd
lobby_id.text = "Lobby ID: %s" % Network.active_network.connector
```

And finally, to show all of the connected players, we just need to loop through `Network.connected_players` to get their network ids and usernames.
```gd
connected_players.text = "Connected players:"
	for player in Network.connected_players:
		connected_players.text += "\n%s : %s" % [player, Network.connected_players[player].name]
```

And all together:

```gd
func _update_lobby_info(_opt_peer_id: int = 0, _opt_player_info: Dictionary = {}) -> void:
	network_id.text = "Network ID: %s" % multiplayer.get_unique_id()
	lobby_id.text = "Lobby ID: %s" % Network.active_network.connector
	connected_players.text = "Connected players:"
	for player in Network.connected_players:
		connected_players.text += "\n%s : %s" % [player, Network.connected_players[player].name]
```

That's it! You have successfully created your own network UI that allows you to choose between Enet and Steam, host and connect to a lobby, view lobby information, and disconnect! From here you can flesh out your connection screen, implement the built in ready rpcs to allow the players to ready up, or just about anything else! If you run into any issues with the plugin, or would like to see any features added to it, just open an issue in this repository and I will see what I can do.