---
title: "Vibe Coding 30d"
description: ""
date: 2026-11-30T00:00:00+08:00
draft: false
categories: ["it"]
tags: ["AI"]
url: /vibe-coding-30d/
---

OpenAI 的 Tibo 的 X 上开启了 28 天的活动，声称每天至少推出一项对大多数 Codex / Work 用户有意义的产品改进。

趁着活动我也开通了一个月的 ChatGPT Plus 会员，也开始了我的一个月 Vibe Coding 活动。

上一次 Vibe 用的还是 GPT 5.2 ，接着是 GLM 5.3 Flash ，项目复杂一点就出各种问题。

这次下定决心，要把 Electron / Webview 的应用从我的电脑里驱逐出去，16GB 内存的 Mac 真用不起那么多浏览器啊！

## 应用

### [TermiRS](https://github.com/ariakeumi/Termirs)

由于本人编程能力为零以及 GPT Plus 的 Token 有限，从零开始写 SSH 终端有点难，所以选择找个好用的 SSH 终端二次开发。

选中了 [since2006/shell-rs](https://github.com/since2006/shell-rs) ，Rust + GPUI ，丝滑流畅，功能齐全。

原版 UI 实在有点丑，界面也塞了好多东西。

我移除大多数按钮和元素，顶部标签页改成侧边栏的，像 Arc 浏览器那样，终端 UI 被一层毛玻璃包裹，好看。

目前最满意的应用，完成后基本没遇到啥 BUG，是我心中完美 SSH 终端的样子。

![](TermiRS.png)

### [TypeRS](https://github.com/ariakeumi/Typers)

基于 [manyougz/velotype](https://github.com/manyougz/velotype) 开发，Rust + GPUI，原版没怎么为 macOS 优化，UI 很丑，BUG 也较多。

直接照抄了 Typora 的 UI 和功能，基本还原 Typora 的使用体验。

目前处在边用边修 BUG 的状态。

![](TypeRS.png)

### [FileX](https://github.com/ariakeumi/FileX)

macOS 最让我头疼的就是 Finder 的使用体验，远不如 Windows 的资源管理器。

之前用 Qspace 替代 Finder，开心版经常闪退，正版不到一百块，本来想买，后来还是觉得自己 Vibe 更好，Qspace 冷启动速度太慢了，内存占用也偏高，开发者太听用户的了，加了很多很多用不上的功能。

FileX 基于 [cristipufu/strata-files](https://github.com/cristipufu/strata-files) 开发，SwiftUI ，只保留了双窗口，但启动速度比 Qspace 快太多了，也是我最常用的应用。

![](FileX.png)

### [Readers](https://github.com/ariakeumi/Readers)

基于 [yuhangch/panda-reader](https://github.com/yuhangch/panda-reader) 开发，依旧 Rust + GPUI ，替代 Reeder 。

![](Readers.png)

### [MiniMail](https://github.com/ariakeumi/MiniMail)

这个终于是零从开发的项目了，一个简单的邮件客户端，只为接收邮件通知和查看最近邮件，可以添加多个邮箱。

Swift 开发，内存占用控制在 100MB 以内。

![](MiniMail.png)

### [NaviMusic](https://github.com/ariakeumi/NaviMusic)

基于 [CassetteLab/cassette](https://github.com/CassetteLab/cassette) 开发，一个简单的 Navidrome 客户端。

![](NaviMusic.png)

### IINABOX

一个连接 EMBY 、 Jellyfin 和 飞牛影视的简单媒体库客户端，播放会调用 IINA 播放器，IINA 播放体验比 Infuse 和 Vidhub 等一众媒体库应用都要好，所以我做了这个。

![](IINABOX.png)

## 总结

近期总共消耗了 20 多亿 Token，大部分是 6.1 Sol ，价值 300 刀以上，这个 20 刀的 GPT Plus 算是让我用回本了。

另外，我能用自然语言描述清楚的 BUG ，GPT 6.1 Astra 都能修复，棒棒的！

~~甚至有了逆向 QQ 做一个原生 QQ 客户端的想法。~~

![](GPT-Plus.png)
