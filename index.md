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

- [Android 锁屏后网络应用掉线？别忘了电池优化与待机](articles/android-screen-off-network-disconnect.html) — 用亮屏、锁屏和充电状态对照定位后台网络或应用行为。（技术）
- [Windows 显示无 Internet，网页却能打开？先查联网状态探测](articles/windows-no-internet-icon-website-works.html) — 用 TCP 连通性与实际应用行为判断系统网络图标是否误报。（技术）
- [手机、平板、电脑一起用，机场或 VPN 服务怎么选？](articles/choose-network-plan-multi-device.html) — 用设备兼容、并发规则、切网与后台稳定性评估多端网络服务。（分享推荐）

- [Windows 代理已打开，终端却不上网？检查 WinHTTP 与应用代理](articles/windows-winhttp-system-proxy-difference.html) — 区分 Windows 系统代理、WinHTTP 和应用自己的代理配置。
- [macOS 代理已开启，终端 curl 和 Git 却连接失败怎么办？](articles/macos-proxy-enabled-terminal-not-working.html) — 核对 macOS 网络代理、终端环境和应用实际连接路径。

持续补充独立技术教程；本文档与文章中的示例可独立使用。

维护者：[悦通 JoyTun.Net](https://joytun.net/) · [反馈技术问题](https://github.com/joytuner/desktop-mobile-network/issues)

## 悦通 JoyTun.Net 机场推荐（自家推广）

电脑、平板、手机切换网络频繁的用户，可以根据所需客户端支持、连接表现和实际使用需求选择网络订阅。悦通 JoyTun.Net 是本专题维护方旗下机场服务，欢迎前往官网了解具体信息。

**[访问悦通 JoyTun.Net 官网，了解服务与注册方式](https://joytun.net/)**
