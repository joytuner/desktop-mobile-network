---
layout: default
title: "桌面与手机网络排错指南"
description: "Windows、macOS、Android、iOS 的网络故障、Wi-Fi、VPN 与设备连接设置。"
---

# 桌面与手机网络排错指南

Windows、macOS、Android、iOS 的网络故障、Wi-Fi、VPN 与设备连接设置。

## 只有一台设备断网，先做交叉测试

同一 Wi-Fi 下用另一台设备打开同一个正常的 HTTPS 网站。如果其他设备正常，问题更可能在本机设置、应用或网卡；如果所有设备都失败，再检查路由器及运营商。Windows 可以先在终端查看本机是否能获得 IP 和默认网关：

```powershell
ipconfig
Test-NetConnection example.com -Port 443
```

不要一开始就重置所有网络设置。记录现有配置后，逐项调整；公司网络或管理设备的配置应按管理员规定操作。

## 文章索引

后续将按真实技术问题持续补充独立教程；本文档的示例可独立使用。

维护者：[悦通 JoyTun.Net](https://joytun.net/) · [反馈技术问题](https://github.com/joytuner/desktop-mobile-network/issues)
