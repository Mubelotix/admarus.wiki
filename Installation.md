This page will help you setup Admarus binaries.
There are two ways to get these binaries:

- Downloading pre-built packages (unavailable yet), covered in this page
- Building from source, covered in the [dedicated page](build-from-source)

## Downloading pre-built packages

You can download Admarus from [the release page](https://github.com/Mubelotix/admarus/releases).
The published versions are expected to be more stable, but might lack new features.

## Installing the daemon

First, please move the `admarusd` binary somewhere appropriate.

```bash
# Place it next to ipfs
sudo mv admarusd /usr/local/bin/admarusd
```

While it is possible to launch the daemon manually each time you need it, it is recommended to keep it running in the background. This will contribute to the network by making the documents you pinned with Kubo available for search. Since Admarus is written in Rust and takes advantage of libp2p's asynchronous architecture, it uses extremely small resources when idle.

### Port forwarding

Admarus listens for other nodes on TCP port `4002` (Kubo is on port `4001`).
To be able to contribute search results to the network, please open this port.
This must be done both with your OS-provided firewall and on your Internet router.
Look for instructions given by your particular OS and ISP.
Hole-punching will be supported in the future.

*Note: Failure to open this port will not prevent you from using the Admarus network.*

If you manage to get your computer reachable from the outside, you need to tell the daemon about the public addresses it can be reached from.
When running the `admarusd` binary, add the `external-addrs` option for each address.

```bash
# Replace IPV6_ADDR and IPV6_ADDR with the corresponding values
admarusd --external-addr=/ip4/IPV4_ADDR/tcp/4002 --external-addr=/ip6/IPV6_ADDR/tcp/4002

# If you have a domain name
admarusd --external-addr=/dns4/domain.tld/tcp/4002 --external-addr=/dns6/domain.tld/tcp/4002
```

### Running the daemon

There are many ways to run the daemon but let's cover using systemd. If you are not using systemd, then you are probably smart enough to figure this out on your own.

```service
# In /etc/systemd/system/admarusd.service

[Unit]
Description=Admarus Gateway daemon
After=network.target
StartLimitBurst=5
StartLimitIntervalSec=300

[Service]
Type=simple
User=admarusd
Environment=RUST_LOG=admarusd=debug,kamilata=warn
ExecStart=/usr/local/bin/admarusd
Restart=on-failure
RestartSec=1

[Install]
WantedBy=multi-user.target
```

The above service runs admarusd as the user `admarusd`. It's not required so you could just remove the line, but here is how to create this user if you want to make things right:

```bash
sudo useradd admarusd
```

Now, here is how to start and enable the service.

```bash
sudo systemctl daemon-reload
sudo systemctl start admarusd
sudo systemctl enable admarusd
```

## Installing the WebUI

Installing the webui is entirely optional since an hosted version can be found at [admarus.net](https://admarus.net) both with HTTP and IPFS. Self-hosting a static version of the webui is generally not recommended to regular users. The online version is easier to use and provides updates automatically. However, power-users might want to directly control what they run.

Unlike Kubo, the Admarus daemon doesn't provide a local webui out of the box. The `webui` folder needs to be hosted locally. If you compiled from source, you may find this folder at `admarus/webui/dist`.

Hosting using the default python server:

```bash
cd webui
python3 -m http.server 8083
```

Hosting using IPFS:

```bash
ipfs add -r webui
```

## Next Steps

You should now be able to play with Admarus and play with the examples shown in the [Getting Started](getting-started) page.
