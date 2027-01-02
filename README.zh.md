<img src="icon.png" width="96" alt="Veli">

# 路由器上的 Veli

[English](README.md) · [Русский](README.ru.md) · **简体中文** · [العربية](README.ar.md) · [فارسی](README.fa.md)

在路由器上装一次 Veli，电视、游戏机和家里的其他设备就都走它。免费。

[文档](https://velivpn.com/zh/docs/routers/) · [网站](https://velivpn.com/zh/router/)

- [哪些路由器](#哪些路由器)
- [需要准备](#需要准备)
- [从应用安装](#从应用安装)
- [一条命令安装](#一条命令安装)
- [Keenetic、Netcraze 和 ASUS](#keeneticnetcraze-和-asus)
- [MikroTik](#mikrotik)
- [哪些设备走 Veli](#哪些设备走-veli)
- [常用命令](#常用命令)
- [遇到问题时](#遇到问题时)
- [卸载](#卸载)

## 哪些路由器

| 固件 | 怎么装 |
|---|---|
| OpenWrt 21.02 到 25.12、ImmortalWrt 24.10 | 软件包，在 LuCI 里有设置页面 |
| Keenetic、Netcraze、刷了 Merlin 的 ASUS | 通过 Entware，路由器保留自己的固件。目前只在模拟器上验证过 |
| RouterOS 7.21.2 及更新版本的 MikroTik，ARM 和 x86 | 在容器里运行，手动安装。目前只在模拟器上验证过 |

| 处理器 | 例如 |
|---|---|
| 64 位 ARM | GL.iNet GL-MT3000 和 GL-MT6000、小米 AX3000T、Cudy WR3000、NanoPi R4S |
| 32 位 ARM | Netgear R7800、Linksys WRT3200ACM、GL.iNet GL-B1300、Turris Omnia、Netgear R7000 |
| MIPS 小端 | 小米路由器 4A 千兆版、Redmi AC2100、GL.iNet GL-MT300N-V2 |
| MIPS 大端 | TP-Link Archer C7 和 A7、GL.iNet GL-AR750S |
| x86-64 | 迷你主机、旧电脑、虚拟机 |
| RISC-V | VisionFive 2 |

**不适用：** 闪存 8 MB 的路由器、MIPS 处理器的 MikroTik，以及 TP-Link、小米、华为和腾达的原厂固件。其中很多可以刷上 OpenWrt：在 openwrt.org 上查一下你的型号。

想知道自己的处理器，在路由器上运行 `cat /etc/openwrt_release`，看 `DISTRIB_ARCH` 这一行。安装程序也会自己检查：如果没有适合这台路由器的 Veli，它会直接说明，不做任何改动。

## 需要准备

- 16 MB 闪存和 64 MB 内存，最好有 128 MB
- 能通过 SSH 登录路由器。OpenWrt 默认就已开启
- 用来连接的东西：你自己 Veli 服务器的链接，或者含有 Veli 服务器的订阅

还没有服务器？[电脑上的 Veli](https://github.com/velivpn/veli) 大约 15 分钟就能装好一台。

## 从应用安装

<p>
<img src="images/zh/install.webp" width="70%" alt="应用正在路由器上安装 Veli">
</p>

这是最简单的办法。电脑要连在这台路由器的网络里。

1. 在[电脑上的 Veli](https://github.com/velivpn/veli) 里打开「配置」→「添加」→「路由器」。
2. 填入路由器的地址，通常是 `192.168.1.1`，以及路由器页面的密码。新装的 OpenWrt 没有密码。
3. 选择用什么连接：自己的服务器、订阅或其他链接。
4. 点「安装」。

路由器会成为「配置」里的一行。在那里选择哪些设备走 Veli、更换服务器和更新。

## 一条命令安装

在路由器的 SSH 里运行：

```
wget -O- https://velivpn.com/routers/install.sh | sh
```

然后在路由器页面上打开「服务」→「Veli」，粘贴链接或订阅，再开启 Veli。用命令也可以：

```
echo 'veli://…' | veli-node router set --from -
uci set veli.main.enabled=1
uci commit veli
/etc/init.d/veli restart
```

页面的语言与 LuCI 一致。想自己选，就加上 `--lang en`、`ru`、`zh-cn` 或 `ar`：

```
wget -O- https://velivpn.com/routers/install.sh | sh -s -- --lang en
```

再次运行这条命令就会更新 Veli。怎样添加软件源并手动安装软件包：[手动安装](https://velivpn.com/zh/docs/routers/command/)。

## Keenetic、Netcraze 和 ASUS

Veli 通过 Entware 装在路由器固件旁边。

**Keenetic 和 Netcraze。** 在路由器设置里添加组件「Open Package support」和「Kernel modules for Netfilter」。如果列表里没有后者，请先添加「IPv6」。然后按厂商的说明安装 Entware。SSH 用的是 Entware 的登录：用户 `root`，端口 222，刚装好时密码是 `keenetic`。请改掉它。

**ASUS。** 需要 Merlin 固件和一个 U 盘。打开 SSH，登录，运行 `amtm` 并选择 `ep`：这样就装好了 Entware。

之后从应用安装，或者在 Entware 的 SSH 里运行：

```
opkg update
opkg install wget-ssl ca-bundle
wget -O- https://velivpn.com/routers/install.sh | sh
```

路由器自己的界面里没有 Veli 页面：设置都在应用里。本页的 `uci` 命令只适用于 OpenWrt。

## MikroTik

Veli 在容器里运行，RouterOS 保持不变。需要手动安装：镜像、两个脚本和三条命令都在[文档](https://velivpn.com/zh/docs/routers/)里。需要 RouterOS 7.21.2 或更新版本，处理器为 ARM、ARM64 或 x86。hEX、hEX Refresh、hAP lite 和 hAP ac lite 不适用。

## 哪些设备走 Veli

默认全家都走。如果只想让部分设备走，可以在应用的路由器页面上选择，或者用命令：

```
uci set veli.main.devices=only              # all 全家，only 仅这些，except 除这些以外
uci add_list veli.main.device=192.168.1.20
uci commit veli
/etc/init.d/veli restart
```

请在路由器的 DHCP 设置里给这些设备分配固定地址。

本国网站可以直连，这样银行和本地服务照常打开。开关在应用的路由器页面上，也在 LuCI 的 Veli 页面上。

需要知道的：

- Veli 切换服务器时，家里不会绕过它上网
- Veli 运行期间，家里的 IPv6 处于关闭状态，否则设备可能会绕过它
- 订阅到期后，家里直接上网，直到续期
- Veli 会在夜间自动更新

## 常用命令

```
veli-node router status      # 用什么连接、有哪些服务器、期限到什么时候
logread | grep veli          # 它在做什么
/etc/init.d/veli stop        # 停止，路由器恢复原来的上网方式
/etc/init.d/veli restart
veli-node router forget      # 从路由器上移除链接
```

## 遇到问题时

| 看到什么 | 怎么办 |
|---|---|
| 应用登录不了路由器 | 地址就是路由器页面的地址。电脑要连在它的网络里。如果从未设置过密码，此栏留空 |
| `opkg` 或 `apk` 提示签名有问题 | 再运行一次安装命令：它会添加我们的密钥 |
| 开启后没有网络 | 检查路由器的时间。时间服务器应答之前，Veli 会等待。然后查看 `logread \| grep veli` |
| 网络断了几秒钟 | 路由器切换到了另一台服务器 |
| 路由器访问不了 velivpn.com | 从应用安装：应用会自己把文件带过去 |

更多：[遇到问题](https://velivpn.com/zh/docs/routers/trouble/)

## 卸载

让路由器恢复原样，链接和密钥也会删除：

```
wget -O- https://velivpn.com/routers/install.sh | sh -s -- remove
```

## 提问和报告问题

请在 [velivpn/veli 里新建一个 issue](https://github.com/velivpn/veli/issues)，写明路由器的型号和固件版本。请不要公开你的链接和密钥。

软件包放在 velivpn.com 上，并且有签名：路由器会自己校验签名。代码目前是私有的。这个仓库用来放下载链接和文档。

[条款](https://velivpn.com/zh/terms/) · [隐私](https://velivpn.com/zh/privacy/)
