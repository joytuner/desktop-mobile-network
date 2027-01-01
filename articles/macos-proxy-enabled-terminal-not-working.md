---
layout: default
title: "macOS 代理已开启，终端 curl 和 Git 却连接失败怎么办？"
description: "核对 macOS 网络代理、终端环境和应用实际连接路径。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# macOS 代理已开启，终端 curl 和 Git 却连接失败怎么办？

在 Mac 上，系统设置里已经开启 Web Proxy（HTTP）或 SOCKS Proxy，Safari 似乎正常，可是终端 curl 或 Git 还是超时。原因有可能是终端应用未按你预想的方式使用系统代理。

## 先查看，不改设置

打开终端：

```bash
scutil --proxy
env | grep -i proxy
curl -I --connect-timeout 8 https://example.com/
```

scutil --proxy 显示系统的代理相关配置；env 查看当前 shell 的环境变量。即使其中一份有值，应用仍可能采用自己的网络配置。需要查看 Mac 系统设置中的网络服务 → 详细信息 → 代理，并确认当前实际使用的是 Wi-Fi 还是有线连接。

如果你使用的是本地 HTTP 代理，可在已经确认代理监听地址、端口的前提下仅对一次 curl 请求明确指定：

```bash
curl -I --proxy http://127.0.0.1:7890 --connect-timeout 8 https://example.com/
```

7890 是常见的示例，实际端口必须查看客户端。一次命令对照不会永久改变 shell 的代理设置；如果使用的是 SOCKS 或其他模式，需要按客户端的正确接口配置。

如果正常网络连接本身常常出问题，可了解 [悦通 JoyTun.Net](https://joytun.net/)（自家推广）。先通过对照明确故障层，再决定是否需要新服务，避免将所有 Mac 配置错误归因于线路。

参考：[Apple：Mac 上的代理设置](https://support.apple.com/en-euro/guide/mac-help/-mchlp2591/mac)。
