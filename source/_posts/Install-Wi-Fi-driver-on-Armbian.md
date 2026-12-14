---
title: Install Wi-Fi driver on Armbian
date: 2026-12-14 10:36:42
tags:
  - Armbian
  - Wi-Fi
  - driver
categories:
  - Linux
excerpt: "Instruction of how to install wifi-driver on an Armbian (Take rtl8188eus as example)"
---

当在较新的 Armbian 内核（如 `6.1.172-vendor-rk35xx`）中插入 USB 无线网卡（如 Comfast `RTL8188EUS`）后，若 `armbian-config` 无法识别，通常是因为系统缺少对应的内核驱动模块。本文档记录了完整的排查、临时联网及源码编译安装驱动流程。

---

## 1. 硬件与驱动状态排查

插入 USB 无线网卡后，通过以下命令确认硬件是否被识别以及驱动是否加载：

1. **检查 USB 设备识别情况**
   ```bash
   lsusb
   ```
   > **确认标准：** 列表中能看到类似 `ID 0bda:8179 Realtek Semiconductor Corp. RTL8188EUS 802.11n Wireless Network Adapter` 的设备信息，说明硬件与 USB 供电正常。

2. **检查内核版本与无线接口**
   ```bash
   uname -r
   ip link show
   lsmod | grep -i -E "8188|rtl"
   ```
   > **问题定位：** 如果 `ip link show` 中只有 `lo` 和有线网卡 `end0`（无 `wlan0` 或 `wlx...` 接口），且 `lsmod` 无输出，说明当前内核未包含或未加载该芯片的驱动。

---

## 2. 临时通过有线共享连接外网（用于下载编译依赖）

在无线网卡未就绪前，可以通过网线连接 Windows 11 笔记本，利用笔记本的 Wi-Fi 网络共享（ICS）为 Armbian 提供临时外网环境：

1. **Windows 11 端开启共享**
   * 按 `Win + R` 输入 `ncpa.cpl` 打开“网络连接”。
   * 右键已联网的 Wi-Fi 适配器 -> **属性** -> **共享**，勾选“允许其他网络用户通过此计算机的 Internet 连接来连接”，并选择连接开发板的“以太网”。
   * 确认该有线网卡的 IPv4 地址已自动分配为 `192.168.137.1`。（*注：若之前已开启但无法转发流量，可取消勾选保存后再重新勾选以重启 ICS 服务，并临时关闭代理软件的 TUN 模式*）。

2. **Armbian 端配置临时 IP 与路由**
   若 DHCP 未自动分配地址，可手动添加同网段 IP 和默认网关：
   ```bash
   ip addr add 192.168.137.10/24 dev end0
   ip route add default via 192.168.137.1 dev end0
   ```
   验证连通性：
   ```bash
   ping -c 4 192.168.137.1   # 测试与笔记本网关连通性
   ping -c 4 8.8.8.8         # 测试公网连通性
   ```
   *(若能 ping 通 IP 但无法解析域名，可在 `/etc/resolv.conf` 中添加 `nameserver 8.8.8.8`)*

---

## 3. 安装内核头文件与编译工具

编译外部内核模块需要匹配当前内核版本的 `linux-headers` 以及基础编译工具链：

1. **更新软件源并搜索匹配的头文件包**
   ```bash
   sudo apt update
   apt search linux-headers
   ```
   > **提示：** 厂商定制内核（如 `6.1.172-vendor-rk35xx`）在软件源中的头文件包名通常不带小版本号，例如 `linux-headers-vendor-rk35xx`。

2. **安装头文件及编译依赖**
   ```bash
   sudo apt install -y linux-headers-vendor-rk35xx build-essential dkms git
   ```
   验证头文件目录是否就绪：
   ```bash
   ls -la /lib/modules/$(uname -r)/build
   ```

---

## 4. 编译并加载 RTL8188EUS 驱动

1. **克隆开源驱动源码并编译安装**
   ```bash
   git clone https://github.com/lwfinger/rtl8188eu.git
   cd rtl8188eu
   make
   sudo make install
   ```

2. **加载驱动模块并验证网卡接口**
   ```bash
   sudo modprobe 8188eu
   ip link show
   ```
   > **确认标准：** 此时 `ip link show` 列表中应出现新的无线网卡接口（如 `wlan0` 或 `wlx...`）。

---

## 5. 配置 Wi-Fi 连接

1. **启动网络配置工具**
   ```bash
   sudo armbian-config --cmd BNS001
   ```
2. **连接无线网络**
   * 在列表中选择新出现的无线网卡接口。
   * 若列表未扫描出热点或提示 `Enter hidden network SSID`，直接手动输入目标 Wi-Fi 的准确名称（区分大小写，注意 RTL8188EUS 仅支持 **2.4GHz** 频段），随后输入密码完成连接。
3. **最终验证**
   断开临时网线后，测试无线网络连通性：
   ```bash
   ip addr show wlan0
   ping -c 4 8.8.8.8
   ```