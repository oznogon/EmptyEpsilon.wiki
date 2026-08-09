**UNSUPPORTABLE AND EXPERIMENTAL. Upstream controls the Steam store listing, which prevents a fully supportable implementation.**

Steam Networking allows players connect to each other's EmptyEpsilon games over the internet without configuring routers, port forwarding, or firewalls. Instead of connecting directly to a server's IP address, EmptyEpsilon uses Steam's peer-to-peer (P2P) relay service, which routes traffic between players who are friends on Steam.

The server host doesn't need to open any ports, and players don't need to type an IP address.

> If your server and players are on the same local network, see [[LAN (local network) play]]. For playing over the internet with a dedicated server that doesn't require Steam, see [[Internet play]].

## Requirements

To use Steam play, all participants must:

- Run a **Steam build of EmptyEpsilon**, either the version distributed through Steam, or a build compiled with the Steam SDK. For build instructions, see [[Build with Steam support]].
- Have the **Steam client running and logged in**.
- Be **friends on Steam** with the server host.
- Run the **same EmptyEpsilon version number**. (EmptyEpsilon clients can't connect with incompatible servers.)

## Host a game

1. Launch your Steam build of EmptyEpsilon. See [[Steam play]]. On macOS, see [macOS notes](#macos-notes).
1. Click "Host game".
1. Optionally set a server name, password, GM control code, and port as usual. These settings are described in the [[LAN (local network) play]] guide.
1. Click "Start server", then select and start a scenario as usual.

   While your server is running, EmptyEpsilon tells Steam you're in-game, and your Steam friends who are also running EmptyEpsilon will see you listed as a server they can join.

   Your server remains joinable through Steam for as long as it's running, whether it's on the ship selection screen or in an active game.

## Join a game

1. Launch your Steam build of EmptyEpsilon. See [[Build with Steam support]]. On macOS, see [macOS notes](#macos-notes).
1. Click "Start client".

   The server list shows a **Steam:** entry for every Steam friend running the Steam build of EmptyEpsilon, regardless of whether they're hosting a server.
1. Click your friend's entry to select it, then click "Connect".

   EmptyEpsilon connects to your friend through Steam's P2P relay. If the friend is hosting a server, you'll connect and proceed to ship selection.

   If the friend isn't hosting (for example, they're just browsing the menu or playing as a client on another server), the connection times out after a short while and EmptyEpsilon returns to the server list with an error.

## Server passwords

If the server has a password set, you'll be prompted to enter it after connecting, just like on LAN or internet servers.

## Troubleshooting

- **A friend isn't listed under Steam:** Make sure the friend is running the Steam build of EmptyEpsilon *and* that the Steam client is running and logged in on their system. The friend must also be on your Steam friends list. Friends whose Steam profile privacy settings hide their in-game status might not appear.
- **"Failed to connect":** The friend is running EmptyEpsilon but isn't hosting a server, so there's nothing to connect to. Ask them to start a server, or check that your EmptyEpsilon version matches theirs.
- **Version mismatch:** All players must run the same EmptyEpsilon version. Update or change your builds so everyone matches.
- **Steam won't start / initialization errors:** Make sure the Steam client is running and you're logged in before launching EmptyEpsilon. Steam builds launched outside the Steam client require a `steam_appid.txt` file containing `1907040` next to the executable.
- **"Invalid platform" error when launching from Steam:** This happens on macOS, where the EmptyEpsilon Steam app has no macOS build and can't be launched through the Steam client. Launch the locally-built app bundle directly instead (see [macOS notes](#macos-notes)).
- **Players are on the same LAN but can't use Steam:** Steam play requires both players to be online in Steam. If Steam is unavailable, use [[LAN (local network) play]] instead.

## macOS notes

The EmptyEpsilon Steam app (AppID `1907040`) ships only Windows and SteamOS/Linux builds. To play via Steam on macOS:

1. Add EmptyEpsilon to your Steam library via the Steam website or another device.
1. Install a locally built Steam build.
1. Add a `steam_appid.txt` file containing `1907040` in the same app bundle subfolder as the binary, at `EmptyEpsilon.app/Contents/MacOS/steam_appid.txt`, so the game initializes the Steam API as AppID 1907040.
1. Ensure that the Steam client is running and logged in so the game can initialize the Steam API.
1. Launch EmptyEpsilon from the app bundle by double-clicking it or running `EmptyEpsilon.app/Contents/MacOS/EmptyEpsilon` from the command line).

For build details and the macOS-specific fixes in the code, see [[Build with Steam support]].

## How it works

When a server starts, EmptyEpsilon opens a Steam P2P listen socket (`CreateListenSocketP2P`) alongside its normal TCP listener. Any Steam friend who connects through Steam P2P joins the server like any other client, including the auth handshake, server password, and voice chat.

When you open the server browser, EmptyEpsilon checks which of your Steam friends are currently in-game in the EmptyEpsilon app and lists them as Steam servers.

Connecting to a friend opens a Steam P2P connection (`ConnectP2P`) to their Steam ID. Steam's relay network handles NAT traversal, so no ports need to be forwarded.

## Headless and dedicated servers

A headless or dedicated server can also be reached via Steam, but the machine running it must have the Steam client installed, running, and logged in, because EmptyEpsilon initializes the Steam API on startup.

