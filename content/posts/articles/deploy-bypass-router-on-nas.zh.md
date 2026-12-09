---
title: "ImmortalWrt 旁路由 NAS 虚拟机部署"
date: 2026-12-08T16:49:20+08:00
draft: true
tags: ["openwrt", "nas", "home"]
categories: ["notes"]
authors:
- "leehyon"
---

起因是 Switch 下载数字版游戏太慢了，同时 Apple TV 有时也需要走代理。家里已经有一台绿联 DXP4800 Plus，与其再买一台软路由，不如先在 NAS 上跑一台 ImmortalWrt 虚拟机。

## 网络拓扑

本文用的是单网卡、同网段方案。主路由继续负责接入互联网和分配地址，ImmortalWrt 通过桥接接入同一个家庭局域网。

```mermaid
flowchart TD
    Internet["互联网"] --- Router["主路由<br/>192.168.5.1 · 提供 DHCP"]
    Router --- LAN["家庭局域网<br/>192.168.5.0/24"]

    subgraph NAS["绿联 DXP4800 Plus"]
        VM["ImmortalWrt 旁路由（虚拟机）<br/>192.168.5.5"]
    end

    LAN ---|单网卡桥接| VM
    LAN --- Devices["Switch / Apple TV / 其他设备"]
```

| 设备 | IPv4 地址 | 默认网关 | DNS |
| --- | --- | --- | --- |
| 主路由 | `192.168.5.1` | 由上联决定 | 保持原配置 |
| ImmortalWrt | `192.168.5.5/24` | `192.168.5.1` | `192.168.5.1` |
| 使用旁路由的客户端 | 同网段内的不冲突地址 | `192.168.5.5` | `192.168.5.5` |
| 其他客户端 | 由主路由 DHCP 分配 | 保持原配置 | 保持原配置 |

替换为自家网段时，要同时调整地址、前缀和网关。给虚拟机选一个不在 DHCP 动态分配范围内的地址，或在主路由上把这个地址绑定给虚拟机网卡的 MAC，避免地址冲突。NAS 本身的网关不需要改。

## 下载镜像并导入 UGOS Pro

本文使用 ImmortalWrt **25.12.2 x86-64** 的 [ext4、UEFI、QCOW2 镜像](https://downloads.immortalwrt.org/releases/25.12.2/targets/x86/64/immortalwrt-25.12.2-x86-64-generic-ext4-combined-efi.qcow2.gz)。先解压 `.gz`，把得到的 `.qcow2` 作为**已有系统盘**导入。选的是 `combined-efi` 镜像，虚拟机就用 UEFI 启动。

![在 UGOS Pro 中导入 ImmortalWrt 系统盘](https://images.kohsruhe.com/2026/ugnas-import-immortalwrt.png)

| 配置项 | 建议 |
| --- | --- |
| CPU / 内存 | 2 vCPU / 2 GB |
| 系统盘 | 使用导入的 QCOW2；需要更多空间时再扩容 |
| 启动方式 | UEFI |
| 网卡 | 优先 VirtIO |
| 网络模式 | 桥接到 NAS 接入家庭局域网的网卡 |
| 自动启动 | 开启 |

扩展 QCOW2 的虚拟容量不等于扩展来宾系统里的分区和 ext4 文件系统。装插件前用 `df -h /` 查看实际可用空间。

## 配置 ImmortalWrt 的 LAN

下面的命令假设唯一的虚拟网卡已绑定到 `lan`，可先用 `ip link` 和 `uci show network.lan` 确认。在控制台设置 root 密码，再配置静态地址。这里先删除旧的 IPv4 地址和 DNS 配置再写入，避免 `add_list` 把新值追加到出厂值后面。

```sh
passwd

uci set network.lan.proto='static'
uci -q delete network.lan.ipaddr
uci -q delete network.lan.netmask
uci add_list network.lan.ipaddr='192.168.5.5/24'
uci set network.lan.gateway='192.168.5.1'
uci -q delete network.lan.dns
uci add_list network.lan.dns='192.168.5.1'

uci set dhcp.lan.ignore='1'
uci set dhcp.lan.ra='disabled'
uci set dhcp.lan.dhcpv6='disabled'
uci set dhcp.lan.ndp='disabled'

uci commit network
uci commit dhcp
reboot
```

也可以在 LuCI 的「网络 → 接口 → LAN」里完成这些设置。「忽略此接口」关闭的是 LAN 上的 DHCPv4 服务，不需要为此停掉 `dnsmasq`，客户端仍可以向旁路由查询 DNS。

![在 LuCI 中关闭 LAN 的 DHCPv4 服务](https://images.kohsruhe.com/2026/openwrt-dhcp-ignore.png)

本文只配置了 **IPv4 旁路由**。关闭 ImmortalWrt 在 LAN 上的 RA、DHCPv6 和 NDP 代理，不等于关闭整个网络的 IPv6。只要主路由还在广播 IPv6 默认路由，客户端的 IPv6 流量就可能继续直走主路由。排查时可以在支持的测试客户端上临时关闭 IPv6；如果希望 IPv6 也经过旁路由，需要另行设计 IPv6 路由和代理规则，不必为本文的配置关掉全家的 IPv6。

桥接完成后，从同网段电脑打开 `http://192.168.5.5/`。再在虚拟机里确认默认路由和 DNS，先排除基础网络问题：

```sh
ip -4 route show default
ping -c 3 192.168.5.1
nslookup example.com
```

默认路由应经由 `192.168.5.1`。如果电脑连不上管理页，先回虚拟机控制台检查 `ip -4 addr`、LAN 绑定和桥接网卡，再检查地址冲突或 VLAN 隔离。

## 安装代理插件和 mihomo 内核

[官方 x86-64 软件包清单](https://downloads.immortalwrt.org/releases/25.12.2/targets/x86/64/immortalwrt-25.12.2-x86-64.manifest)显示，25.12.2 已预装 `dnsmasq-full`，使用的包管理器是 `apk`。本文的镜像不需要先卸载或替换 `dnsmasq`。如果用的是其他镜像，可以先检查：

```sh
apk info -e dnsmasq-full
dnsmasq --version
```

我这里用的是 **CordCloud 插件**，不是 OpenClash。插件、mihomo 内核和订阅配置是三样东西：先从可信渠道获取与当前 ImmortalWrt 版本、x86-64 架构和 `apk` 包管理器兼容的插件包，按供应商说明安装；旧版 `.ipk` 不能直接用 `apk` 安装。插件界面、内核版本要求和存放路径可能随版本变化，以实际安装版本的说明为准。

如果插件界面下载内核失败，可以先看它要求的版本，再去 [mihomo Releases](https://github.com/MetaCubeX/mihomo/releases) 下载 **Linux amd64** 二进制包。若提供多个 CPU 指令集变体，选虚拟机支持的版本，不确定时优先选兼容版。

![在插件界面确认内核版本](https://images.kohsruhe.com/2026/clash-settings-version.png)

确认插件要求的路径是 `/etc/cordcloud/core/clash_meta` 后，把解压出来的二进制在电脑上命名为 `clash_meta`，上传到虚拟机：

```sh
scp ~/Downloads/clash_meta root@192.168.5.5:/tmp/clash_meta
```

如果新版 `scp` 报错说远端不支持 SFTP，再用 `scp -O` 重试。若已有内核，先停插件并备份原文件；然后在 ImmortalWrt 中执行：

```sh
chmod 0755 /tmp/clash_meta &&
    /tmp/clash_meta -v &&
    mkdir -p /etc/cordcloud/core &&
    mv /tmp/clash_meta /etc/cordcloud/core/clash_meta
```

普通执行权限 `0755` 足够，不要给内核设置 `4755`（setuid）。`-v` 能确认二进制可执行，但不能证明插件规则已生效。最后在插件中导入订阅或本地配置，按该版本的说明启用针对 **LAN 客户端**的透明代理和 DNS 接管，并检查启动日志。不要把订阅链接、管理页或代理控制端口暴露到公网。