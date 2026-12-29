---
title: "阿里云 AccessKey 泄露与 VPS 被入侵事件复盘"
description: ""
date: 2026-12-30T01:30:00+08:00
draft: false
categories: ["it"]
url: /aliyun-hack/
---

## 突发

2026 年 12 月 29 日晚 21:50 分，收到阿里云的电话和短信轰炸，说我的阿里云 AccessKey 存在异常调用。

![](aliyun-sms.png)

打完那把游戏赶紧登录阿里云后台，发现攻击者已经用 AccessKey 调用阿里云 API 对我的阿里云香港服务器进行了一系列操作。

![](aliyun-access-keys-events.png)

```
21:49:29	DescribeCloudAssistantStatus	检查云助手状态
21:49:31	DescribeSecurityGroups	枚举安全组
21:49:40	DescribeInstanceAttribute	查询服务器属性
21:49:42	DescribeSecurityGroupAttribute	查询安全组规则
21:50:03	RunCommand	远程执行 Shell 命令
21:50:09–21:51:22	DescribeInvocations / Results	查询命令执行结果
22:00:06	DescribeDisks / KeyPairs	枚举磁盘和 SSH 密钥
22:00:16	ImportKeyPair	导入 SSH 密钥
22:00:24	AttachKeyPair	成功绑定 SSH 密钥
22:00:29	CreateSnapshot	创建磁盘快照
22:00:33	RebootInstance	重启服务器
22:01:19	DescribeInstances	查询服务器
```

随后攻击者成功绑定了自己的 SSH 密钥，并重启服务器。

接着我登录阿里云香港的 VPS ，发现攻击者已经通过 SSH 登录了。

95.134.245.29 便是攻击者用的跳板服务器 IP，这台机器已经是别人的形状了！

```text {linenos=false, class="ssh-log"}
Dec 29 22:03:27 aliyun-hk sshd-session[984]: Accepted publickey for root from 95.134.245.29 port 58080 ssh2: ED25519 SHA256:pU+lMHPKROgIFXy24Yjr62D0Gttn4auCdfqGZb+7GZY
Dec 29 22:04:06 aliyun-hk sshd-session[1058]: Accepted publickey for root from 95.134.245.29 port 50726 ssh2: ED25519 SHA256:pU+lMHPKROgIFXy24Yjr62D0Gttn4auCdfqGZb+7GZY
Dec 29 22:05:18 aliyun-hk sshd-session[1286]: Accepted publickey for root from 95.134.245.29 port 50922 ssh2: ED25519 SHA256:pU+lMHPKROgIFXy24Yjr62D0Gttn4auCdfqGZb+7GZY
Dec 29 22:05:56 aliyun-hk sshd-session[1348]: Accepted publickey for root from 95.134.245.29 port 54520 ssh2: ED25519 SHA256:pU+lMHPKROgIFXy24Yjr62D0Gttn4auCdfqGZb+7GZY
```

赶紧在阿里云后台停用泄露的 AccessKey ，然后停止 VPS，重装系统，冷静下。

攻击者还试图修还我域名 umi.im 的解析记录，但是这个域名早被我卖掉了，新域名 NS 在 Cloudflare 上。

| 属性 | 内容 |
| --- | --- |
| 域名 | `umi.im` |
| 主机记录 | `_verify395` |
| 类型 | TXT |
| 记录值 | `verify395-20261229` |
| 记录 ID | `2137910251566665728` |

## 排查泄露源

思来想去，才发觉有个部署在 Cloudflare Worker 上的项目，叫 阿里云 CDT 流量监控与自动化熔断工具( [cdt-monitor-worker](https://github.com/ariakeumi/cdt-monitor-worker) )，用来监控阿里云 VPS 的流量，到了阈值就关机，防止超流量扣费。

这个项目的阿里云 AccessKey 和 AccessKey Secret 是明文储存的，我给管理页面设置了用密码管理器生成的强密码，不可能暴力破。

![](cdt-monitor-worker.png)

让 GPT 查了 Worker 日志，这个 阿里云 CDT 流量监控与自动化熔断工具 我是几个月都没访问过的，日志也确实没访问记录。

直到 2026 年 12 月 29 日晚 20:47 分，开始有人访问，仅仅过了不到一小时，晚 21:42 分，攻击者就攻破了这个工具，登录成功并盗走了阿里云 AccessKey 。

| 日期及时间 | HTTP 请求次数 | 备注 |
| --- | ---: | --- |
| 12月23日至28日 | **0** | 无 HTTP 调用 |
| 12月29日 00:00–20:47 | **0** | 无 HTTP 调用 |
| **20:47–20:48** | **1** | 🟠 首次出现访问 |
| 20:48–21:39 | 0 | 无访问 |
| **21:39–21:40** | **2** | 🟠 再次出现访问 |
| **21:40–21:42** | **42** | 🔴 大量异常请求 |
| **21:42–21:43** | **10** | 🔴 攻击者首次登录成功 |
| **21:43–21:49** | **36** | 🔴 持续访问 |
| 21:49:29 | — | 攻击者开始操作阿里云 ECS |

期间只有 3 次登录失败，肯定是通过某种方式绕过了登录验证。

```
21:40:55	管理员登录失败
21:40:58	管理员登录失败
21:41:01	管理员登录失败
21:42:55	管理员登录成
```

## 疑似泄露原因

以下全部为 GPT-6.3 Astra 分析，我搞不明白。

排查 CDT Worker 生产代码后，发现以下安全问题：

| 风险等级 | 安全问题 | 状态 |
| --- | --- | --- |
| 🔴 严重 | 会话签名密钥存在公开的固定默认值 | 已确认 |
| 🔴 严重 | 管理配置接口返回完整 AccessKeySecret | 已确认 |
| 🔴 严重 | 管理员密码明文存储并返回前端 | 已确认 |
| 🔴 严重 | D1 数据库明文保存云服务密钥 | 已确认 |
| 🟠 高危 | 初始化过程缺少独立身份验证 | 已确认 |
| 🟠 高危 | SMTP 密码、Telegram Token 等随配置返回 | 已确认 |
| 🟡 中危 | 会话 Cookie 缺少 Secure 属性 | 已确认 |
| 🟡 中危 | 部分监控状态无需登录即可读取 | 已确认 |

目前高度怀疑攻击者利用了 CDT 系统自身的认证缺陷，但由于缺少完整访问日志，尚无法确认具体攻击手法。

## 时间线

| 时间 | 事件 |
| --- | --- |
| 20:47 | CDT Worker 出现近七天内首次 HTTP 请求 |
| 21:39 | CDT Worker 再次收到两次 HTTP 请求 |
| 21:40–21:42 | 两分钟内收到 42 次 HTTP 请求，其中 17 次返回 403 |
| 21:40:55 | 攻击者第一次尝试登录 CDT，失败 |
| 21:40:58 | 第二次登录失败 |
| 21:41:01 | 第三次登录失败 |
| **21:42:55** | **攻击者成功登录 CDT 管理后台** |
| 21:44:55 | 攻击者再次成功登录 |
| 21:44:56 | 再次出现登录失败记录 |
| **21:49:29** | **攻击者开始使用阿里云 AccessKey 操作 ECS** |
| 21:49:31 | 查询安全组 |
| 21:49:40 | 查询服务器实例属性 |
| 21:50:03 | 通过云助手远程执行命令（RunCommand） |
| 21:54:14 | 访问 STS 安全令牌服务 |
| 21:54:39 | 访问 RAM 权限管理服务 |
| 21:55:03 | 访问阿里云 DNS 服务 |
| 22:00:06 | 查询磁盘和 SSH 密钥对 |
| 22:00:16 | 导入 SSH 密钥对 |
| 22:00:24 | 将 SSH 密钥对绑定至 VPS |
| 22:00:29 | 创建磁盘快照 |
| **22:00:33** | **重启 VPS** |
| 22:01:19 | 最后一次发现攻击者使用该 AccessKey 查询 ECS 实例 |

## 经验教训

1. 部署在公网的服务一定要做好安全审计，如无必要，别暴露在公网
2. API Token 专用，千万别给完整权限
3. 公网服务开启访问日志，否则事后很难完整还原攻击过程