# Installation

We do not provide pre-built binaries yet.  
See [this page](build-from-source) to build Admarus for source in order to get binaries.

## Daemon

You should now have an `admarusd` binary, as well  
G

## WebUI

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

