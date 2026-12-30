[English](README.md) | 简体中文

# 用雷电网桥远程控制另一台电脑

用一根雷电（Thunderbolt）线直连两台电脑，再通过 [Sunshine](https://github.com/LizardByte/Sunshine)（被控端）和 [Moonlight](https://github.com/moonlight-stream/moonlight-qt)（控制端）进行远程控制。线缆提供了直连网络路径，Moonlight 仍有可能选用 Wi-Fi。请按第 4 节的方法核对实际串流路径。

**已测试的组合：macOS 作被控端，Linux 作控制端。** 我的 MacBook 屏幕坏了，所以用 Fedora 笔记本来控制它，主要是日常桌面操作，不是玩游戏。其他组合也许可行，但我没有试过。

| | 被控端 | 控制端 |
| --- | --- | --- |
| 机器 | MacBook Pro 13"，M1，8 GB | 联想 ThinkBook 14 G4 IAP，i5-1240P，Iris Xe |
| 系统 | macOS Sonoma 14.8 | Fedora 44，KDE Plasma，Wayland |
| 软件 | Sunshine 2026.914.233613 | Moonlight 6.2.0（Flatpak） |
| 网桥地址 | `10.0.0.1` | `10.0.0.2` |

按联想的[雷电 4 线缆规格](https://support.lenovo.com/ca/en/accessories/acc500305-lenovo-thunderbolt-4-cable-07m-overview-and-parts)，部件号 4X91K16968 对应的标称长度为 0.7 米。

## 1. 配置网桥

下面使用 `10.0.0.0/16` 网段。如果家里或公司的网络已经在用 `10.0.x.x`，请给两台机器换一个私有网段。

### macOS

1. 接好雷电线。
2. 打开**系统设置 → 网络 → 雷雳网桥 → 详细信息**（macOS 中文界面把“雷电”写作“雷雳”）。如果看不到这一项，请先[添加“雷雳网桥”服务](https://support.apple.com/zh-cn/guide/mac-help/mchld53dd2f5/mac)。
3. 在 **TCP/IP** 中，把**配置 IPv4** 设为**手动**，IP 地址填 `10.0.0.1`，子网掩码填 `255.255.0.0`，路由器留空。
4. 可选：在**硬件**中改为手动配置，把 MTU 自定义为 `9000`。两台机器的 MTU 要一致。

### Linux（NetworkManager）

连上 Mac 后，先查找 Linux 上的接口。[雷电网络驱动](https://docs.kernel.org/admin-guide/thunderbolt.html#networking-over-thunderbolt-cable)可以为每个雷电端口创建单独的接口。

```bash
nmcli device status
```

示例用 `thunderbolt0` 同时作为接口名和新连接的名称。如果实际接口名不同，请在下文所有 Linux 命令中替换这个名称。连接只需新建一次，以后重新接线时直接按下文的步骤启用。

IPv4 和 IPv6 各自的 `never-default` 选项可以防止该连接成为相应协议的默认路由。[IPv6 仅限本地链路](https://www.networkmanager.dev/docs/api/latest/nm-settings-nmcli.html)的配置可以避免网桥从路由器通告中学习路由和 DNS 服务器。

```bash
nmcli connection add type ethernet con-name thunderbolt0 ifname thunderbolt0 \
  ipv4.method manual ipv4.addresses 10.0.0.2/16 ipv4.never-default yes \
  ipv6.method link-local ipv6.never-default yes
```

仅在 Mac 上也选了 MTU 9000 时，才需要对这个连接执行下面的命令。

```bash
nmcli connection modify thunderbolt0 802-3-ethernet.mtu 9000
```

无论是否调整过 MTU，接下来都要启用连接，并核对显示的 MTU 是否和 Mac 一致。

```bash
nmcli connection up thunderbolt0
ip link show dev thunderbolt0
```

我测试时把 Fedora 上的这个接口放在了 firewalld 的 `trusted` 区域。**首次测试请保留现有防火墙策略。** [trusted 区域](https://firewalld.org/documentation/zone/predefined-zones.html)会接受这个接口上的所有入站连接，对端也能访问与串流无关的服务。[重新加载防火墙](https://firewalld.org/documentation/man-pages/firewall-cmd.html)还可能清除其他仅在运行时生效的规则。

如果使用 firewalld，可以用下面的命令查看当前区域，配置不会改变。

```bash
firewall-cmd --get-zone-of-interface=thunderbolt0
```

我没有在这套硬件上测试过限制更严格的区域对 Moonlight 的影响。如果还需要从对端连入 SSH，请按本地防火墙策略，仅对指定的对端放行这项服务。

### 检查连接

```bash
ip route get 10.0.0.1                # 应显示 "dev thunderbolt0"
ping -c 5 10.0.0.1                   # 我这里不超过 1 ms
ping -c 3 -M do -s 8972 10.0.0.1     # 仅在两端 MTU 都设为 9000 时使用
```

## 2. 在 Mac 上配置 Sunshine

这一步需要你还能看到并操作 Mac 的画面。**请在可信网络中完成初始设置。** 设置 `bind_address` 前，[Sunshine 的默认配置](https://docs.lizardbyte.dev/projects/sunshine/v2026.914.233613/md_docs_2configuration.html)会监听所有接口，并允许局域网设备访问管理页面。

1. 本文的 M1 机型使用[测试版本发布页](https://github.com/SunshineStream/Sunshine/releases/tag/v2026.914.233613)中的 `Sunshine-macOS-arm64.dmg`。打开 DMG，把 `Sunshine.app` 拖进“应用程序”。[这个版本的安装说明](https://docs.lizardbyte.dev/projects/sunshine/v2026.914.233613/md_docs_2getting__started.html)将 macOS 支持标为实验性功能。选择其他版本时，请核对 macOS 版本和处理器要求。
2. **以应用的方式**启动，不要在终端里直接运行它的可执行文件（[原因](#鼠标能移动但点击无效)）：

   ```bash
   open -a /Applications/Sunshine.app
   ```

3. 在**系统设置 → 隐私与安全性**中，为 Sunshine 开启**屏幕录制**权限（用于画面，不同系统版本的名称可能略有不同）和**辅助功能**权限（用于鼠标和键盘）。这个版本可能还会请求麦克风权限。在 Sonoma 上使用原生系统音频采集时，将 **Audio Sink** 留空。调整权限后重启 Sunshine。
4. 在 Mac 本机打开 `https://localhost:47990`。默认证书是自签名证书，请核对地址后再继续，为 Sunshine 单独设置用户名和密码。
5. 退出 Sunshine，编辑 `~/.config/sunshine/sunshine.conf`，然后重启 Sunshine。已有的配置项请直接修改。下面的地址请换成 Mac 的网桥地址。

   ```ini
   bind_address = 10.0.0.1
   address_family = ipv4
   upnp = disabled
   ```

`bind_address` 指定本机的监听地址。路由可达该地址的其他设备仍可能连接服务。网页管理界面会移到 `https://10.0.0.1:47990`，重启后请确认可以打开。局域网串流的加密选项需要单独设置，这个版本默认关闭。

如果 Mac 接电源时仍会休眠，串流期间可以在 Mac 的终端中运行 [`caffeinate`](https://github.com/apple-oss-distributions/PowerManagement/blob/main/caffeinate/caffeinate.8)。`-s` 选项在接入电源时阻止系统休眠。用完按 Ctrl+C 结束。

```bash
caffeinate -s
```

显示器休眠是单独控制的。如果显示器休眠后串流黑屏，接电源时可以试试 `caffeinate -s -d`。使用 `-d` 时，即使换成电池供电，显示器也可能保持点亮。请打开笔记本上盖，在自己的 Mac 上确认效果。这些命令不会更改已保存的电源设置。

## 3. 在 Linux 上配置 Moonlight

运行 `flatpak remotes`，确认已启用名为 `flathub` 的远程仓库。如果没有，请先按 [Fedora 的 Flathub 设置指南](https://flathub.org/setup/Fedora)配置，再安装 [Moonlight](https://flathub.org/apps/com.moonlight_stream.Moonlight)。

```bash
flatpak install flathub com.moonlight_stream.Moonlight
flatpak run com.moonlight_stream.Moonlight
```

1. 在设置中关闭**自动在本地网络上查找计算机**（[原因](#串流悄悄走了-wi-fi)）。
2. 手动添加电脑，地址填 `10.0.0.1`。
3. Moonlight 显示 PIN 码后，在 Mac 上打开 `https://10.0.0.1:47990`。登录后进入 **PIN** 页面，输入自己客户端显示的 PIN 码并填写设备名称，确认配对成功。
4. 开始桌面串流。

我使用的设置：

| 设置 | 值 |
| --- | --- |
| 分辨率 | 2560x1600（Mac 屏幕的原生分辨率） |
| 帧率 | 60 FPS |
| 码率 | 150 Mbps |
| 编码格式 | 自动（实际选用 HEVC） |
| 垂直同步、帧速调节 | 关闭 |
| 为远程桌面而不是游戏优化鼠标 | 开启 |
| 显示模式 | 无边框窗口 |

在 [Moonlight 的快捷键](https://github.com/moonlight-stream/moonlight-docs/wiki/Setup-Guide)中，`Ctrl+Alt+Shift+S` 显示统计信息，`Ctrl+Alt+Shift+Z` 释放或捕获鼠标键盘，`Ctrl+Alt+Shift+Q` 结束串流，被控端的应用仍会继续运行。

如果 Super 键在 Mac 上不能当 Command 键用，先试试**右 Alt**（右 Option）。[这个版本的 Sunshine 的 macOS 说明](https://docs.lizardbyte.dev/projects/sunshine/v2026.914.233613/md_docs_2getting__started.html)写明，右 Option 映射到 Command。Moonlight 也提供**捕获系统快捷键**选项。实际效果需要结合键盘布局和 Wayland 桌面确认。我没有在这套设备上测试这些按键映射。

## 4. 确认串流真的走了网桥

`ping` 正常并不能说明问题。我当时 ping 只有 1 ms，视频却一直走 Wi-Fi。

先核对 Moonlight 实际连接的地址是否为 Mac 的网桥地址。分别在串流前、画面持续运动时和断开串流后查看 RX 字节数的变化。[接口计数器](https://docs.kernel.org/networking/statistics.html)会统计收到的所有流量，检查时请暂停其他文件传输。

```bash
ip -s link show thunderbolt0
```

Moonlight 的日志可以显示实际连接的地址以及会话结束时的统计信息。先退出 Moonlight，再用下面的命令启动新会话。命令会打印新建的私有日志文件路径。分享日志片段前请检查其中的设备名和地址。

```bash
log=$(mktemp "${TMPDIR:-/tmp}/moonlight.log.XXXXXXXX") && {
  printf 'Moonlight log  %s\n' "$log"
  flatpak run com.moonlight_stream.Moonlight > "$log" 2>&1
}
```

## 常见问题

### 串流悄悄走了 Wi-Fi

Moonlight 启动两秒后，自动发现（mDNS）把 `10.0.0.1` 换成了 Mac 的 Wi-Fi 地址。关闭自动发现并手动添加主机即可。在 Mac 上设置 `bind_address` 也能让 Sunshine 不再监听 Wi-Fi。

### 鼠标能移动，但点击无效

原因是 Sunshine 从终端启动，macOS 把辅助功能权限算到了终端头上。退出后改用 `open -a /Applications/Sunshine.app` 启动。

### 找不到 `thunderbolt0`

没插线或对方没开机时，这是正常现象。重新连接后，如果没有自动启用，运行 `nmcli connection up thunderbolt0`。

### 打不开 Sunshine 网页管理界面

设置 `bind_address` 后，要访问 `https://10.0.0.1:47990`。Sunshine 启动时，这个地址必须已经存在于 Mac 上，所以请先检查网桥，再重启 Sunshine。日志位于 `~/.config/sunshine/sunshine.log`。

### 画面静止时帧率很低

这次测试中，画面静止时串流帧率较低。判断帧率之前，请在被控端显示持续运动的画面，例如播放本地视频。

### 在我这里无害的日志

- `Encoder did not produce IDR frame when requested`，开始时出现一次
- `setpriority() failed`，由 Flatpak 沙盒引起
- Mac 上的手柄警告

## 需要用实际硬件确认的项目

这些示例需要可用的雷电网络连接、Mac 和控制端。请在自己的设备上检查接口名、路由和 MTU，再确认配对、画面与声音采集、键鼠输入以及休眠后的重新连接。实际使用的网络路径、编码格式、帧率和延迟都需要在串流时验证。

| | Wi-Fi | 雷电网桥 |
| --- | --- | --- |
| 平均网络延迟 | 7 ms | 1 ms |
| 因网络抖动丢弃的帧 | 1.49% | 0.17% |

两种连接各测了一次，每次约 20 秒。

网桥测试样本中，2560x1600 下控制端的解码、排队和渲染合计为 3.73 ms。之后我在 Mac 上用 120 Hz 虚拟显示器尝试更高的帧率。画面持续运动时，这台 M1 在 2880x1620 下约为 67 FPS，在两种较低的分辨率下约为 90 FPS。这些测试无法单独定位瓶颈。降低分辨率后操作更跟手，但文字太模糊，所以我最后还是用 2560x1600、60 FPS。

我没有测量端到端延迟。全部测试数据和局限见[实验记录](docs/experiments.zh-CN.md)。

## 参与贡献

欢迎分享其他被控端、控制端和线材的测试结果。请注明硬件、系统、软件版本、分辨率，以及测试时画面是否在运动。

## 许可证

© 2026 [dingzy53](https://github.com/dingzy53)，[CC BY 4.0](LICENSE)
