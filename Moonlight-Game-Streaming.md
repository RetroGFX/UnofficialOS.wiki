# Using Moonlight Game Streaming

UnofficialOS supports Moonlight Game Streaming, which allows to connect to your local computer running [Moonlight](https://moonlight-stream.org/) and stream AAA games.

## Setup Moonlight on your local PC
Please follow standard guide to setup Moonlight on your home PC, [link](https://github.com/moonlight-stream/moonlight-docs/wiki/Setup-Guide).

## Setup Moonlight in UnofficialOS
The setup requires pairing with your local PC running Moonlight and then populating Moonlight Streaming tab with all your games. After those are completed, you can select an individual game to start streaming.

### Pair with your local PC
* On your UnofficialOS device press "start" button to go into Emulation Station Main Menu
* Select "MOONLIGHT GAME STREAMING" submenu
* Please note the "PAIRING PIN" at the bottom of the window
* You can also specify "SERVER IP" address, but it should be detected automatically
* Select "PAIR WITH SERVER" option
* Now, go to the local PC and enter PIN to continue the pairing process
* You should see a confirmation message on your device
* The paring process should complete

After pairing was successful, select "UPDATE MOONLIGHT GAMES" option. This should query the server for the list of all games and populate Moonlight Streaming tab in Emulation Station.

## Play Games
Find Moonlight Game Streaming tab in Emulation Station. Select the game you want to play. The game should start and you should be able to interact with it.

## Remote Playing over internet
* The easiest option is to add your device to your Tailscale network with your local PC. [Read more about Tailscale here](https://github.com/RetroGFX/UnofficialOS/wiki/VPN#tailscale).
* Moonlight allows to open several ports to connect to the local PC to stream over the internet. Setup might be somewhat complicated.
* Another option is to use [WireGuard VPN](https://github.com/RetroGFX/UnofficialOS/wiki/VPN#wireguard) to setup the connection with the device. This approach requires only a single open port, but it requires WireGuard server to be running on your local network.