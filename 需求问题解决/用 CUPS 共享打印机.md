# 用 CUPS 共享打印机

## 需求和环境

实验室有两台富士施乐激光打印机。校园网需要在电脑上登录，打印机无法独立完成认证。把两台打印机接到已经联网的 Ubuntu 主机，由 CUPS 接收 Windows 和 Mac 发来的打印任务。

```text
Windows / macOS
    │ 校园网，IPP / TCP 631
    ▼
d3070.fang604.top（Ubuntu，运行 CUPS）
    ├── USB → DocuPrint P118 w
    └── USB → DocuPrint M118 w
```

- **服务器**为 `d3070-MS-7C73`，Ubuntu 20.04，校园网接口为 `enp6s0`。
- **域名**为 `d3070.fang604.top`。ddns-go 会把 A 记录更新到主机当前的校园网 IPv4，客户端可以一直使用域名。
- **打印入口**为 [CUPS 打印机列表](http://d3070.fang604.top:631/printers/)。客户端需要能够访问主机的 TCP 631 端口。

| 打印机 | USB ID | CUPS 队列名 | 服务端驱动 |
| --- | --- | --- | --- |
| Fuji Xerox DocuPrint P118 w | `0550:017d` | `P118w` | Brother HL-1200 series，brlaser v6 |
| Fuji Xerox DocuPrint M118 w | `0550:017f` | `M118w` | Brother DCP-1600 series，brlaser v6 |

两条队列默认使用 **A4、600 dpi、普通纸**。两种 brlaser 驱动都已在对应实体打印机上用测试页验证。

## 在 Ubuntu 上配置 CUPS

### 安装软件并识别 USB 设备

先给打印机通电，把 USB 线接到 Ubuntu 主机，再安装 CUPS 与 brlaser。

```bash
sudo apt update
sudo apt install cups printer-driver-brlaser cups-ipp-utils
sudo systemctl enable --now cups.service
lsusb -d 0550:
sudo lpinfo -v
lpinfo -m | grep -Ei 'HL-1200|DCP-1600'
```

`lsusb` 用来核对上表的 USB ID，`lpinfo -v` 用来查 CUPS 识别到的 `usb://` 设备地址。两台设备难以区分时，可以逐台插拔核对。`/dev/usb/lpN` 的编号可能变化，以型号、USB ID 和 CUPS 设备地址区分。

### 创建队列并开启共享

在 Ubuntu 本机打开 [CUPS 管理页面](http://localhost:631/admin)，选择 **Administration → Add Printer**。用有 CUPS 管理权限的 Ubuntu 账号登录，根据上表分别选择 USB 设备和驱动，填写对应队列名，勾选 **Share This Printer**。建好后把默认纸型设为 A4。

<img src="Z:\Public\images\image-20261123194628993.png" alt="image-20261123194628993" style="zoom:50%;" />

在两个队列的 **Maintenance** 菜单各打一张测试页，先在服务器侧确认实际出纸。确认后开启网络共享。

```bash
sudo cupsctl --share-printers --remote-any
sudo lpadmin -p P118w -o printer-is-shared=true
sudo lpadmin -p M118w -o printer-is-shared=true
ss -ltn '( sport = :631 )'
```

当前部署中 CUPS 在 IPv4 和 IPv6 全接口监听，能连接 TCP 631 的客户端可以提交打印任务。服务配置和共享命令见 [Ubuntu CUPS 文档](https://ubuntu.com/server/docs/how-to/networking/cups-print-server/) 和 [CUPS Printer Sharing](https://openprinting.github.io/cups/doc/sharing.html)。

### 让 CUPS 接受域名请求

实际遇到过域名已解析到正确 IP，使用 IP 可以打开 CUPS，使用域名却返回 **HTTP 400**。CUPS 会校验请求中的主机名，需要在 `/etc/cups/cupsd.conf` 的全局位置加入实际使用的域名。

```conf
ServerAlias d3070.fang604.top
```

改动前先备份配置。改动后先通过语法检查，再在打印队列空闲时重启服务。

```bash
sudo cp -a /etc/cups/cupsd.conf "/etc/cups/cupsd.conf.bak-$(date +%F-%H%M%S)"
sudoedit /etc/cups/cupsd.conf
sudo cupsd -t && sudo systemctl restart cups.service
```

重启后可以用域名打开队列页面，并用 IPP 查询两台打印机。`ServerAlias` 的用法见 [cupsd.conf 手册](https://openprinting.github.io/cups/doc/man-cupsd.conf.html)。

## 在客户端添加打印机

### Windows

先在浏览器打开 [CUPS 打印机列表](http://d3070.fang604.top:631/printers/)。能看到两台队列后，在支持 `-IppURL` 的管理员 PowerShell 中按需添加。

```powershell
Add-Printer -Name 'Fuji Xerox DocuPrint P118w @ d3070.fang604.top' -IppURL 'http://d3070.fang604.top:631/printers/P118w'
Add-Printer -Name 'Fuji Xerox DocuPrint M118w @ d3070.fang604.top' -IppURL 'http://d3070.fang604.top:631/printers/M118w'
```

添加后在打印机属性中打印测试页。之前用 IP 添加过同一台设备时，即使给新队列换了名字，Windows 也可能提示「指定的打印机已存在」。先在设置里确认旧队列没有待打印任务，再逐台删除旧条目、添加域名条目并测试。如果原队列是默认打印机，添加后重新选择默认打印机。命令参数见 [Microsoft Add-Printer 文档](https://learn.microsoft.com/en-us/powershell/module/printmanagement/add-printer?view=windowsserver2025-ps)。

本机已完成两台打印机的域名切换。Windows 测试页任务 `P118w-18` 和 `M118w-19` 都被 CUPS 记录为完成。

### macOS

在 **系统设置 → 打印机与扫描仪 → 添加打印机** 中切换到 **IP** 页签。两台打印机分别添加。

| 字段 | 填写内容 |
| --- | --- |
| 地址 | `d3070.fang604.top` |
| 协议 | Internet 打印协议（IPP），使用默认端口 631 |
| 队列 | `printers/P118w` 或 `printers/M118w` |
| 名称 | 按机身型号填写，便于提交任务时区分 |
| 使用 | 系统为队列检测到的打印软件 |

这是按 Apple 的 IPP 添加流程整理的步骤，本实验室的 Mac 尚未实测。添加后各打一张测试页，检查是否在对应机器出纸。操作入口见 [Apple 的 Mac 打印机设置指南](https://support.apple.com/en-sg/guide/mac-help/-mh14004/mac)。

## 验证与排查

### 检查 IPP 队列

在 Ubuntu 上用域名查询两条队列。`successful-ok` 表示查询成功，同时可以查看队列是否共享和接受任务。

```bash
for queue in P118w M118w; do
  ipptool -tv "ipp://d3070.fang604.top:631/printers/$queue" get-printer-attributes.test
done
```

| 现象 | 先检查什么 |
| --- | --- |
| 两台都连不上 | Ubuntu 是否已登录校园网，域名是否指向 `enp6s0` 的当前地址，客户端能否访问 TCP 631。Windows 可执行 `Test-NetConnection d3070.fang604.top -Port 631`。 |
| IP 正常，域名返回 400 | 检查 DNS 指向以及 `cupsd.conf` 中的 `ServerAlias`，尤其是在还原旧配置后。 |
| 只有一台打不了 | 先用 `lpstat -p -a -v` 看队列是否启用、是否接收任务、是否绑定正确的 USB 设备，再看电源、USB 线、缺纸和卡纸。 |
| 任务显示完成，现场没出纸 | 查看面板和出纸口，核对是否选错队列，再从 Ubuntu 打一张测试页。CUPS 的任务状态只反映服务端处理结果。 |

### 恢复暂停或拒收的队列

先排除卡纸、缺纸或 USB 断线，再恢复队列。下面以 `M118w` 为例。

```bash
lpstat -o M118w
sudo cupsaccept M118w
sudo cupsenable M118w
lp -d M118w /usr/share/cups/data/testprint
```

`cupsaccept` 恢复接收新任务，`cupsenable` 恢复处理任务。最后一条命令会提交测试页。若失败，查看 `sudo journalctl -u cups.service -n 50 --no-pager` 和 `/var/log/cups/error_log`。
