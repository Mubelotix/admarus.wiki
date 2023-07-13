This page will help you setup your installation from Admarus binaries.
There are two ways to get these Admarus binaries:

- Downloading pre-built packages (unavailable yet), covered in this page
- Building from source, covered in the [dedicated page](build-from-source)

## Downloading pre-build packages

Todo

## Installing the daemon

First, please move the `admarusd` binary somewhere appropriate.

```bash
# Place it next to ipfs
sudo mv admarusd /usr/local/bin/admarusd
```

While it is possible to launch the daemon manually each time you need it, it is recommended to keep it running in the background. This will contribute to the network by making the documents you pinned with Kubo available for search. Since Admarus is written in Rust and takes advantage of libp2p's asynchronous architecture, it uses extremely little ressources when idle.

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