<img src="icon.png" width="96" alt="Veli">

# Veli on a router

Install Veli on the router once, and the TV, the console and everything else at home go through it. Free.

[How to install](https://velivpn.com/docs/routers/) · [Website](https://velivpn.com/router/)

## Install

**From the app.** In [Veli for your computer](https://github.com/velivpn/veli) press "Add" → "Router", type the router's address and password. The app does the rest.

**With one command.** In the router's SSH:

```
wget -O- https://velivpn.com/routers/install.sh | sh
```

If the router can't download over HTTPS: `opkg install wget-ssl ca-bundle`, then the same command again.

Then open "Services" → "Veli" on the router's page, paste a link of your own server or a subscription, and switch Veli on.

**Remove it** and put the router back as it was:

```
wget -O- https://velivpn.com/routers/install.sh | sh -s -- remove
```

## Which routers

| Firmware | How |
|---|---|
| OpenWrt 21.02 to 25.12, ImmortalWrt 24.10 | package, with a page in LuCI |
| Keenetic, Netcraze, ASUS with Merlin | through Entware, the router keeps its firmware. Checked on an emulator so far |
| MikroTik with RouterOS 7.21.2 and newer, ARM and x86 | in a container, by hand. Checked on an emulator so far |

The router needs at least 16 MB of flash and 64 MB of memory. Models and processors: [What is supported](https://velivpn.com/docs/routers/).

## Questions and bugs

Open an [issue in velivpn/veli](https://github.com/velivpn/veli/issues) and say the router's model and firmware version. Please don't post your links and keys.

The packages are on velivpn.com and are signed: the router checks the signature by itself. The code is private for now. This repository is here for the download links and docs.

[Terms](https://velivpn.com/terms/) · [Privacy](https://velivpn.com/privacy/)
