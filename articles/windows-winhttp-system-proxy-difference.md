---
layout: default
title: "Windows 代理已打开，终端却不上网？检查 WinHTTP 与应用代理"
description: "区分 Windows 系统代理、WinHTTP 和应用自己的代理配置。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# Windows 代理已打开，终端却不上网？检查 WinHTTP 与应用代理

Windows 里设置了系统代理，Chrome 能正常浏览，某个开发工具、下载器或系统服务却提示连接超时。不要急着重启或重置所有代理，先弄清楚报错应用到底用的是哪种网络接口。

## 检查 WinHTTP 配置

打开 PowerShell：

```powershell
netsh winhttp show proxy
Get-ChildItem Env: | Where-Object Name -match 'PROXY'
```

第一条显示 WinHTTP 的配置，可能与用户的 Windows 系统代理设置不是同一套；第二条查看当前 PowerShell 进程的代理环境变量。它们也不一定能覆盖各个应用自己单独的设置。

如果输出含有代理地址、账号或密码，公开问题时需要脱敏。

## 再做自己的应用对照

用同一台设备、同一网络，查看出现问题的应用的实际连接日志，并与浏览器请求做比较。如果只有一个应用报错，先查应用文档是否支持系统代理、HTTP_PROXY/HTTPS_PROXY、PAC 或手动配置。公司设备的代理由管理员下发时，不要直接执行 netsh reset 或导入其他代理。

正在比较适用于自身设备的网络服务，也可以了解 **悦通 JoyTun.Net（推广）**：[官网入口](https://joytun.net/)。实际支持的客户端及方式需按服务说明确认；原本的系统配置错误应该先修正。

参考：[Microsoft WinHTTP netsh 命令](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netsh-winhttp)。
