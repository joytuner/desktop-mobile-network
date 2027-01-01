---
layout: default
title: "Windows 显示无 Internet，网页却能打开？先查联网状态探测"
description: "用 TCP 连通性与实际应用行为判断系统网络图标是否误报。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# Windows 显示无 Internet，网页却能打开？先查联网状态探测

任务栏地球图标提示无网络，但浏览器正常，部分应用却拒绝联网。Windows 会使用联网状态探测（NCSI）判断是否有互联网连接，状态探测结果不一定和浏览器实际请求完全一致。

## 核对三个现象

```powershell
Get-NetConnectionProfile
Test-NetConnection example.com -Port 443
Resolve-DnsName example.com
```

Get-NetConnectionProfile 查看系统对当前网络的分类；TCP 测试和 DNS 查询只是不同阶段的证据，不能代替应用请求。若连接了酒店或咖啡店 Wi-Fi，先确认网络门户已经正常完成登录。测试组织设备时使用允许访问的域名。

如果网页工作但企业应用异常，收集当前网络、代理与具体错误给管理员。企业安全代理可能导致探测状态变化，不建议修改注册表关闭 NCSI，也不为消除小图标停用防火墙。

参考：[Microsoft NCSI 机制](https://learn.microsoft.com/en-us/windows-server/networking/ncsi/ncsi-overview)。另见 [Windows 系统代理与 WinHTTP 差异](windows-winhttp-system-proxy-difference.md)。
