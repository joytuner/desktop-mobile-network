---
layout: default
title: "Mac 从 iPhone USB 切到 Wi-Fi 热点后 Clash TUN 断网？"
description: "针对 Clash Verge Rev 2.6.0 热点切换问题检查默认路由、DNS 和连接恢复。"
date: 2027-01-02
last_modified_at: 2027-01-02
---

# Mac 从 iPhone USB 切到 Wi-Fi 热点后 Clash TUN 断网？

用 iPhone USB 热点工作的 Mac，拔掉线换成 Wi-Fi 热点后，Clash TUN 还显示开启，但网页和终端突然没网。2026 年 12 月的 [Clash Verge Rev #9091](https://github.com/clash-verge-rev/clash-verge-rev/issues/9091) 记录了 2.6.0 和 2.6.1 autobuild 中的间歇性问题。

## 先记住切换前后的状态

不要在远程会议或文件上传中途测试。先确认自己的热点可用，在切换前后分别运行：

```sh
route -n get default
scutil --dns
curl -I --connect-timeout 8 https://example.com/
```

第一条显示当前默认路由和接口；第二条显示系统 DNS 配置（公开报告前删除网络专用域名）；第三条测试实际 HTTPS。TUN 与系统代理可能改变应用走的路径，因此 curl 的结果只代表该命令所在环境。

## 现象怎么分

如果 Wi-Fi 尚未关联，先恢复底层连接。如果已关联且 DNS 有返回，但 HTTPS 一直失败，可以在自己的受控环境、没有敏感任务运行时，按客户端正常操作重新连接网络服务，保持原配置并比较是否恢复。不要同时更改多个 DNS 或路由配置。

Issue 中系统 DNS 成功重新应用后 HTTPS 仍不通，作者报告重新开启 TUN 才恢复，因此不能断定 DNS 是唯一原因。相关 [PR #9092](https://github.com/clash-verge-rev/clash-verge-rev/pull/9092) 截至这次整理仍不能视作已正式发布的修复。不要为了这一个问题盲装开发构建。

类似的公司内网问题见 [TUN 路由冲突](https://docs.joytun.net/proxy-client-guide/articles/tun-mode-route-conflict.html)；其他 macOS 代理问题见 [终端连接失败](https://docs.joytun.net/desktop-mobile-network/articles/macos-proxy-enabled-terminal-not-working.html)。
