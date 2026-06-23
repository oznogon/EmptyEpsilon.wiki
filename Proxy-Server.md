EmptyEpsilon can be run as a **proxy server** that only relays traffic from clients to a game server.

Game clients can connect to a proxy server as if it were the game server. This can help distribute client connections across multiple servers, and can allow for easier network traversal for clients that can connect to the proxy but not directly to the game server.

> **Note:** The proxy server does not proxy `httpserver`/HTTP API requests.

## Full proxy preference format

The `proxy` preference uses a colon-delimited format:

```ini
proxy=host:port:password:listenPort:proxyName
```

When the host is set to `listen`, the proxy starts in [**reverse proxy** mode](#configuring-a-reverse-proxy). Otherwise, it operates in [**forward proxy** mode](#configuring-a-forward-proxy).

| Part         | Default    | Description |
| ------------ | ---------- | ----------- |
| `host`       | (required) | Game server IP or hostname, or the word `listen` for reverse proxy |
| `port`       | `35666`    | Game server port |
| `password`   | (empty)    | Password the proxy authenticates clients against |
| `listenPort` | `35666`    | Port the proxy listens on for incoming connections |
| `proxyName`  | (empty)    | If set, the proxy responds to LAN discovery queries, making it visible in the server browser |

On the server side, `serverproxy=host:port` tells the game server to connect to a reverse proxy's address.

## Configuring a forward proxy

1. Start an EmptyEpsilon game server (launch EE, then click "Start Server"). In this example, the game server's IP address is `192.168.0.10`.
1. To create the proxy server, start another EE instance with the `proxy` option set to the game server's IP address, either in the [[Preferences file]]:

   ```ini
   proxy=192.168.0.10
   ```

   or as a command-line parameter (ie. on Windows, from the directory where EE is installed):

   ```sh
   EmptyEpsilon.exe proxy=192.168.0.10
   ```

   > **Note:** Similar to a [[Headless server]], a proxy server does not require and will not launch a graphical client window.
1. Start a player client (launch EE, then click "Start Client").
1. Manually enter the proxy server's IP address; it will not show up automatically in the LAN or Internet server lists unless a `proxyName` is set.

The player client should now be connected to the game server through the proxy server.

## Configuring a reverse proxy

The proxy server can also listen for the game server, which can help with port forwarding or firewall issues as long as the proxy server is running from an accessible server.

For instance, you can use this method to run the game server from your home network, while your players connect to the internet-hosted proxy server to receive updates. You don't need to open or forward ports within your home network, and you can use the GM screen and other server-only functions as if you were running a local network game.

For a more detailed example of a proxy server setup, see [[Setting up a VPS host#serve-as-a-reverse-proxy-to-a-local-server]].

1. Determine the publicly accessible IP address of a server exposed to the internet, such as a virtual private server (VPS). For this example, we'll use the address `203.0.113.0`.
1. Access that server, whether through SSH or a remote desktop option.
1. On that server, start EmptyEpsilon as a reverse proxy listener by setting the `proxy` option to `listen` instead of an IP address.

   For example, to start an internet-hosted proxy server on the server hosted at `203.0.113.0`, access that server and run:

   ```pwsh
   EmptyEpsilon.exe proxy=listen
   ```
1. On your local server, start EmptyEpsilon with the `serverproxy` option set to the reverse proxy server's IP address.

   For example, to connect your local network game server to the reverse proxy we started at `203.0.113.0`, run:

   ```pwsh
   EmptyEpsilon.exe serverproxy=203.0.113.0
   ```
1. Start a server from the EmptyEpsilon UI. On the server configuration screen, confirm that the reverse proxy address is listed.

   <img width="1024" alt="The EmptyEpsilon server configuration UI, with a section that states the server was configured to connect to reverse proxy 203.0.113.0" src="https://github.com/user-attachments/assets/5f0cecd5-034e-42b7-a4ee-d96ec8e8bfde" />

1. After starting the server and selecting a scenario, connect players to the reverse proxy server.

   In our example, players would launch EmptyEpsilon, click the Start client button, and enter the reverse proxy server's IP address of 203.0.113.0.

Your local server should now be controlling the game, and players should now be able to play through the reverse proxy server.
