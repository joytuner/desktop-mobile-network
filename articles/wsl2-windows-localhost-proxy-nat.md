---
layout: default
title: "WSL2 连不上 Windows 的 localhost 代理？先确认 NAT 和 mirrored"
description: "解释 Windows 与 WSL2 的 localhost 边界，检查监听端口和 WSL 网络模式。"
date: 2027-01-02
last_modified_at: 2027-01-02
---

# WSL2 连不上 Windows 的 localhost 代理？先确认 NAT 和 mirrored

Windows 浏览器正常，WSL 里的 curl 却提示连接 127.0.0.1 失败。很多时候这里的 127.0.0.1 并不是 Windows 那一侧，而是 Linux 自己。

## 先做只读检查

在 Windows PowerShell 运行：

```powershell
wsl --version
wsl -l -v
Get-NetTCPConnection -State Listen | Where-Object LocalPort -eq 7890
```

7890 只是示例，换成你获准使用的代理实际端口。看监听地址是回环接口、特定地址还是所有接口。WSL 中再运行：

```bash
ip route show default
curl --connect-timeout 5 -I https://example.com/
```

根据 [Microsoft WSL 网络文档](https://learn.microsoft.com/en-us/windows/wsl/networking)，默认 WSL2 NAT 模式下，Linux 与宿主机网络地址不同；支持 mirrored 模式的环境可通过 localhost 跨两边访问服务。不能只凭操作系统名称猜测，查看自己的 WSL 版本和配置。

如果代理已经开放了获准的本地访问方式，可用它的实际地址和端口进行单次 curl 测试。不要为修这个问题把代理绑定到整个 LAN、降低防火墙策略或关闭 TLS 校验。mirrored networking 有 Windows 版本和 Hyper-V 防火墙等条件，变更前先保存工作并按官方说明检查。

## 终端与 GUI 的区别

浏览器可能用了系统代理，而 WSL 的 curl 自己读取环境配置。命令行失败不代表浏览器故障，也不代表服务商故障。检查时避免打印含账号密码的代理环境变量到公共日志。参见 [WinHTTP 与系统代理区别](https://docs.joytun.net/desktop-mobile-network/articles/windows-winhttp-system-proxy-difference.html) 和 [curl 分段耗时](https://docs.joytun.net/network-troubleshooting/articles/curl-dns-tcp-tls-ttfb-speed-test.html)。
