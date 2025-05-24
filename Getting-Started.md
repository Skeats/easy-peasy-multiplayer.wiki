After installing, you're going to need some kind of UI to allow for connecting to multiplayer networks. If you want a ready-made scene that you can drag and drop into your project, you can find that [Here](https://github.com/Skeats/easy-peasy-multiplayer/tree/main/prefabs/ui/network_ui). If you would like to learn how to make your own UI (Which I would recommend doing, as it also teaches you how to use the plugin), then continue reading.

# Making a network UI

## Network Selection

### UI

This section is where you will choose whether or not you want to use Enet or Steam (or any other network you want to add functionality for). All you really need buttons for each network type, but having a label to explain what they are for can also be helpful.

![image](https://github.com/user-attachments/assets/9ec3a196-2255-4bcc-98bb-4ccc58bd1922)

### Code

The Enet button simply sets the `active_network_type` to Enet, disables the network section, and enables the Enet section.

```gd
func _on_enet_pressed() -> void:
	Network.active_network_type = Network.MultiplayerNetworkType.ENET
	network_tab.visible = false
	enet_connect_tab.visible = true
```

The steam button is slightly more complicated, since we need to look for Steam lobbies as well. Before the call to `Network.list_lobbies`, you can add specific [functions](https://godotsteam.com/tutorials/lobbies/#get-lobby-lists) provided by the GodotSteam API that allows you to filter the contents of your lobby search. By default, the plugin only has one filter applied which limits the search to lobbies that have a name that's the same as in `Network.steam_lobby_info`, and it only happens when your appID is set to 480 (spacewar) to filter out lobbies that don't apply to your game, since there are LOTS of people using 480 for development or... other purposes, and you don't want to see the hundreds of lobbies that aren't related to your game.

```gd
func _on_steam_pressed() -> void:
	Network.active_network_type = Network.MultiplayerNetworkType.STEAM
	network_tab.visible = false
	steam_lobby_browser.visible = true
	for child in steam_lobby_list.get_children():
		child.queue_free()
	Network.list_lobbies()
```

I am also clearing all of the children of the Steam lobby list to make sure that any lobbies from previous browsing don't end up here. This will make more sense in the Steam section.

## General Functions

Before we continue talking about the Enet section, I just want to talk about a couple callback functions that are used in multiple places, because the code for each of them is generic enough that it can be used more than once. <br><br>

Firstly there is the callback function for when a "host" button is pressed. The only actual networking-related code you have to call here is `Network.become_host()` as behind the scenes it will call a different function for each network type.

```gd
func _on_host_pressed() -> void:
	Network.become_host()
	steam_lobby_browser.visible = false
	enet_connect_tab.visible = false
	lobby_tab.visible = true
```
I am also just disabling all of the connection tabs and enabling the lobby info tab, but if you have a main menu and a game scene this is where you would change the active scene to your game scene.<br><br>

The other callback function that is used in multiple places is the function to return to the network connection screen. This is used in the Enet screen, the Steam screen, AND the lobby info screen. This is possible because you can just add a check to see if `Network.active_network` exists, because if it does then that means the client is currently connected to a server, and we can disconnect them.
```gd
func _on_back_to_main_pressed() -> void:
	# Set the main network tab as the only visible tab
	network_tab.visible = true
	enet_connect_tab.visible = false
	steam_lobby_browser.visible = false
	lobby_tab.visible = false

	if Network.active_network:
		Network.disconnect_from_server()
	elif Network.active_network_type != Network.MultiplayerNetworkType.DISABLED:
		Network.active_network_type = Network.MultiplayerNetworkType.DISABLED
```
I also added an exclusive check for if the `active_network_type` is set to `DSIABLED`, because when we are in a connection screen we may not actually have created an instance of the network we are using. Technically we could also call `Network.disconnect_from_server()` if `Network.active_network_type` is set to DISABLED as well, but it would be slightly more performant to just set the variable ourselves, since `disconnect_from_server` also does other things that are required when you are actually in a server.

## Connecting via Enet

### UI

For Enet connections, you only need 4 nodes:
- A LineEdit for entering an IP address
- A join button
- A Host button
- A Back button

Although you may also add more things, like a LineEdit for inputting a custom display name, or using custom ports (although the variable for the port is a constant, so you would have to change that).

![image](https://github.com/user-attachments/assets/31fb028f-b51f-49f7-98b2-e93b420b6803)

If you were wondering what these tabs look like:

![image](https://github.com/user-attachments/assets/82746b3d-910a-4932-98f1-f73a601776ea)
![image](https://github.com/user-attachments/assets/b63b2e0e-5a00-414b-95c7-a72febf6eaea)

(These tabs are not made to look pretty :P)<br><br>

### Code

As far as callback functions for Enet, we have already handled the back and host buttons, so all we need is one for joining. I also opted to attach a signal from the LineEdit for when the text is submitted, but the functionality for both functions are the same.

```gd
## IP LineEdit
func _on_ip_text_submitted(new_text: String) -> void:
	if new_text:
		Network.ip_address = new_text
	else:
		Network.ip_address = "localhost"

	Network.join_as_client()
	enet_connect_tab.visible = false
	lobby_tab.visible = true

## Join Button
func _on_join_enet_pressed() -> void:
	_on_ip_text_submitted(ip.text)
```
All you need to do to connect to a server is set the `Network.ip_address` to the IP that you are connecting to, and then call `Network.join_as_client`, again optionally changing the scene to your main game scene if you have one.

## Connecting via Steam

Connecting via Steam is probably the hardest part of this whole process, which isn't really saying much lol.<br><br>

### UI

For the UI portion of the tab, all we need is a VBoxContainer that will hold all of the lobbies we found, a button to host, and a back button. We don't need a join button as we will be making the lobbies themselves the buttons.

![image](https://github.com/user-attachments/assets/4ef5be2c-6e93-45b6-a6ab-9143d0482cf5)
![image](https://github.com/user-attachments/assets/77f3c85e-6115-472c-a811-cfa7d03478c7)

I included a Label underneath SteamLobbyList as an example for the formatting of the lobby row, it doesn't matter if it stays there because SteamLobbyList gets cleared every time we open this UI.

### Code

If you recall from the Enet section, we called `Network.list_lobbies` at the end of our Steam button's callback function. In order to access the lobbies that were found from that, we need to connect a function to the `Network.lobbies_fetched` signal, like this:
```gd
Network.lobbies_fetched.connect(create_steam_lobby_list) # Put the name of your function here if you are writing this yourself
```
Just put that in the _ready function of your network ui script and you'll be ready to actually list out the lobbies.<br><br>

The signal we just attached gives us an array containing the lobbies that the Network returned. We can't access the data we want quite like you would expect, which I imagine is a limitation of the GodotSteam plugin, but the workaround is still fairly easy.<br><br>

To access the name of a lobby, we need to call the function `Steam.getLobbyData`, passing in the lobby object from the array we obtained, and a string "name" (This can also be used to access any of the data that is defined in Network.steam_lobby_info`).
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
                        # I just used a lambda function for the Callable because i'm lazy and it was only two lines of code.
			Network.steam_lobby_id = lobby
			Network.join_as_client()
		)
```
The connection method is almost identical to Enet, only using the `Network.steam_lobby_id` instead of `ip_address`. Again, here is where you would add code to switch to your main game scene if you have different menu and game scenes.

```gd
# This is the full function for creating the steam lobby items
func create_steam_lobby_list(lobbies: Array) -> void:
	for lobby in lobbies:
		var lobby_name: String = Steam.getLobbyData(lobby, "name")
		var lobby_num_members: int = Steam.getNumLobbyMembers(lobby)

		var button := Button.new()
		button.text = "Lobby Name: %s | Players: %s/4" % [lobby_name, lobby_num_members]
		button.pressed.connect(func():
			Network.steam_lobby_id = lobby
			Network.join_as_client()
		)
		steam_lobby_list.add_child(button)
```

Once you have done all that, all of the logic for choosing a network and connecting to a lobby is complete!<br><br>

> **NOTE:** A tip for testing multiplayer in Godot is going to `Debug > Customize run instances`, enabling `Enable Multiple Instances` and typing the number of instances you want to create. This will allow you to test connecting clients together using Enet.<br> 
> Unfortunately, due to how Steam works, you can't test Steam networking on the same device, but the functionality is identical across both of them, so generally if it works for Enet, it will probably work for Steam too.

## Lobby Info and Disconnecting

Now that you have successfully connected to a server, the only problem is that you cant... see that you have connected... or disconnect...<br>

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

To show the lobby id, we need to check whether the client is using Steam or Enet, so we can access the right variable.

```gd
if Network.active_network_type == Network.MultiplayerNetworkType.ENET:
		lobby_id.text = "Lobby ID: %s" % Network.ip_address
	else:
		lobby_id.text = "Lobby ID: %s" % Network.steam_lobby_id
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
	if Network.active_network_type == Network.MultiplayerNetworkType.ENET:
		lobby_id.text = "Lobby ID: %s" % Network.ip_address
	else:
		lobby_id.text = "Lobby ID: %s" % Network.steam_lobby_id
	connected_players.text = "Connected players:"
	for player in Network.connected_players:
		connected_players.text += "\n%s : %s" % [player, Network.connected_players[player].name]
```

That's it! You have successfully created your own network UI that allows you to choose between Enet and Steam, host and connect to a lobby, view lobby information, and disconnect! From here you can flesh out your connection screen, implement the built in ready rpcs to allow the players to ready up, or just about anything else! If you run into any issues with the plugin, or would like to see any features added to it, just open an issue in this repository and I will see what I can do.