<img src="icon.png" width="96" alt="Veli">

# Veli on a router

**English** · [Русский](README.ru.md) · [简体中文](README.zh.md) · [العربية](README.ar.md) · [فارسی](README.fa.md)

Install Veli on the router once, and the TV, the console and everything else at home go through it. Free.

[Docs](https://velivpn.com/docs/routers/) · [Website](https://velivpn.com/router/)

- [Which routers](#which-routers)
- [What you need](#what-you-need)
- [Install from the app](#install-from-the-app)
- [Install with one command](#install-with-one-command)
- [Keenetic, Netcraze and ASUS](#keenetic-netcraze-and-asus)
- [MikroTik](#mikrotik)
- [Who goes through Veli](#who-goes-through-veli)
- [Useful commands](#useful-commands)
- [If it does not work](#if-it-does-not-work)
- [Remove](#remove)

## Which routers

| Firmware | How |
|---|---|
| OpenWrt 21.02 to 25.12, ImmortalWrt 24.10 | a package, with a page in LuCI |
| Keenetic, Netcraze, ASUS with Merlin | through Entware, the router keeps its firmware. Checked on an emulator so far |
| MikroTik with RouterOS 7.21.2 and newer, ARM and x86 | in a container, by hand. Checked on an emulator so far |

| Processor | For example |
|---|---|
| 64-bit ARM | GL.iNet GL-MT3000 and GL-MT6000, Xiaomi AX3000T, Cudy WR3000, NanoPi R4S |
| 32-bit ARM | Netgear R7800, Linksys WRT3200ACM, GL.iNet GL-B1300, Turris Omnia, Netgear R7000 |
| MIPS, little-endian | Xiaomi Mi Router 4A Gigabit, Redmi AC2100, GL.iNet GL-MT300N-V2 |
| MIPS, big-endian | TP-Link Archer C7 and A7, GL.iNet GL-AR750S |
| x86-64 | a mini PC, an old computer, a virtual machine |
| RISC-V | VisionFive 2 |

**Won't do:** routers with 8 MB of flash, MikroTik on MIPS, and the factory firmware of TP-Link, Xiaomi, Huawei and Tenda. OpenWrt can be installed on many of them: look for your model on openwrt.org.

To find out your processor, run `cat /etc/openwrt_release` on the router and look at `DISTRIB_ARCH`. The installer checks it too, and if there is no Veli for the router, it says so and changes nothing.

## What you need

- 16 MB of flash and 64 MB of memory, 128 MB is better
- SSH access to the router. OpenWrt has it on from the start
- something to connect to: a link of your own Veli server or a subscription that has Veli servers in it

No server yet? [Veli for your computer](https://github.com/velivpn/veli) sets one up in about 15 minutes.

## Install from the app

<p>
<img src="images/en/install.webp" width="70%" alt="The app installs Veli on a router">
</p>

The easiest way. The computer has to be on the router's network.

1. In [Veli for your computer](https://github.com/velivpn/veli) open Profiles → "Add" → "Router".
2. Enter the router's address, usually `192.168.1.1`, and the password of its page. A new OpenWrt has no password.
3. Choose what to connect by: your server, a subscription or another link.
4. Press "Install".

The router becomes a row in Profiles. There you choose who goes through Veli, change the server and update it.

## Install with one command

In the router's SSH:

```
wget -O- https://velivpn.com/routers/install.sh | sh
```

Then open "Services" → "Veli" on the router's page, paste the link or the subscription and switch Veli on. The same by commands:

```
echo 'veli://…' | veli-node router set --from -
uci set veli.main.enabled=1
uci commit veli
/etc/init.d/veli restart
```

The page speaks the language of LuCI. To choose it yourself, add `--lang en`, `ru`, `zh-cn` or `ar`:

```
wget -O- https://velivpn.com/routers/install.sh | sh -s -- --lang en
```

Run the command again to update Veli. How to add the repository and install the packages by hand: [Installing by hand](https://velivpn.com/docs/routers/command/).

## Keenetic, Netcraze and ASUS

Veli goes on beside the router's firmware, through Entware.

**Keenetic and Netcraze.** In the router's settings add the components "Open Package support" and "Kernel modules for Netfilter". If the second one is not in the list, add "IPv6" first. Then put Entware on by the maker's instructions. The login for SSH is Entware's: `root`, port 222, the password right after the install is `keenetic`. Change it.

**ASUS.** You need the Merlin firmware and a USB stick. Turn SSH on, sign in, start `amtm` and choose `ep`: that installs Entware.

Then install from the app, or in Entware's SSH:

```
opkg update
opkg install wget-ssl ca-bundle
wget -O- https://velivpn.com/routers/install.sh | sh
```

There is no Veli page in the router's own interface: the settings are in the app. The `uci` commands on this page are for OpenWrt only.

## MikroTik

Veli runs in a container, and RouterOS stays as it is. It is installed by hand: the image, two scripts and three commands are in the [docs](https://velivpn.com/docs/routers/). You need RouterOS 7.21.2 or newer on ARM, ARM64 or x86. The hEX, hEX Refresh, hAP lite and hAP ac lite won't do.

## Who goes through Veli

The whole home from the start. To send only some devices, choose them on the router's screen in the app, or with commands:

```
uci set veli.main.devices=only              # all, only or except
uci add_list veli.main.device=192.168.1.20
uci commit veli
/etc/init.d/veli restart
```

Give these devices fixed addresses in the router's DHCP settings.

Sites of your own country can go directly, so banks and local services open as usual. It is a switch on the router's screen in the app and on the Veli page in LuCI.

Good to know:

- while Veli changes servers, the home doesn't go online around it
- IPv6 at home is off while Veli runs, otherwise devices could go around it
- if a subscription ends, the home goes out directly until it is renewed
- Veli updates itself at night

## Useful commands

```
veli-node router status      # what it connects by, the servers and the term
logread | grep veli          # what it is doing
/etc/init.d/veli stop        # stop, the router goes out as before
/etc/init.d/veli restart
veli-node router forget      # take the link off the router
```

## If it does not work

| What you see | What to do |
|---|---|
| The app doesn't get into the router | The address is the one of the router's page. The computer has to be on its network. If the password was never set, leave the field empty |
| `opkg` or `apk` complains about the signature | Run the install command again: it adds our key |
| No internet after switching on | Check the router's time. Until a time server answers, Veli waits. Then read `logread \| grep veli` |
| The internet was gone for a few seconds | The router moved to another server |
| The router can't reach velivpn.com | Install from the app: it brings the files itself |

More: [If something is wrong](https://velivpn.com/docs/routers/trouble/)

## Remove

Puts the router back as it was, with the link and the keys deleted:

```
wget -O- https://velivpn.com/routers/install.sh | sh -s -- remove
```

## Questions and bugs

Open an [issue in velivpn/veli](https://github.com/velivpn/veli/issues) and say the router's model and firmware version. Please don't post your links and keys.

The packages are on velivpn.com and are signed: the router checks the signature by itself. The code is private for now. This repository is here for the download links and docs.

[Terms](https://velivpn.com/terms/) · [Privacy](https://velivpn.com/privacy/)
