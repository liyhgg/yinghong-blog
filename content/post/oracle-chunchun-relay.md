---
title: "oracle chunchun relay"
date: 2026-11-30
slug: "oracle-chunchun-relay"
---

---
cms_kind: post
title: 甲骨文云「玄龟开甲」：免费套春川网络落地其他区域、多区域组网
date: 2026-11-30T13:30:00+08:00
draft: false
tags:
  - Oracle Cloud
  - 甲骨文
  - 春川
  - 组网
  - 网络
summary: 用甲骨文免费额度把春川节点当网络入口，靠 DRG+RPC 组网、NLB 套网把流量落地到其他区域（如圣何塞）的两条实践路线。
slug: "oracle-chunchun-relay"
cover:
  image: /images/oracle-chunchun-relay/872362acd25a14ef802169ad0ce24b90c996870a.jpeg
  alt: 甲骨文多区域组网链路示意
---

> **转载说明**：本文整理自 Linux DO 论坛用户 [@wsadkjhl](https://linux.do/u/wsadkjhl) 的帖子
> [甲骨文 云 玄龟开甲 免费套春川网络落地其他区域 多区域组网](https://linux.do/t/topic/2934050)（发布于 2026-09-22）。
> 原文版权归原作者所有，此处仅作个人学习存档，文中配图转存自原帖；如有侵权请联系删除。

## 开始

### ！！！看下图！！！

### 先看下这个图佬们 解决的是什么 可能无解

> ![](/images/oracle-chunchun-relay/872362acd25a14ef802169ad0ce24b90c996870a.jpeg)
>
> 在整个链路里唯一的可控的就是**A**,且只有**2次**机会，因为甲骨文只能订阅**2个**其他区域。
> **A**的变化会产生两个副作用 **1.国际出口变化** 和 **2.A到B的物理距离变化**
> 我们需要的就是这两个副作用 当然还有 **3.甲骨文网络** 的稳定性。

**提醒下: A 不一定是春川，但是甲骨这也没几个好区域,佬们自测哈。**

忘了在哪个佬那看到的这个了 看本地到哪个区域延迟低 网址: **oracle点rui3点com**

**甲骨文区域间延迟参考**

甲骨文区间延迟参考：网络->区域间延迟。

![](/images/oracle-chunchun-relay/c6101507019dcc844af7b7d71c7367ebcf7cf66b.png)

看到 [@1molchuan](https://linux.do/u/1molchuan) 佬的一个帖子[你的甲骨文速度太慢了 不方便做手工了 怎么办才能快一点呢？](https://linux.do/t/topic/2926393)就实践下佬的思路。

**结构：**

1. 组网 drg+rpc
2. 套网 2.1 套网方法1 nlb+组网 2.2 套网方法2 nlb+NAT网关

**drg+rpc组网：** 让多个区域的vcn可以直接走甲骨文内网直接通信。
**套网：** 通过 网络负载平衡（NLB） 实现无实例且免费使用该区网路，连接到其他区。

### 1. 组网 drg+rpc

分为**同租户**跨区域和**跨租户**跨区域（就是是否一个账号）

**drg：** 动态路由网关 Dynamic Routing Gateway
**rpc：** 远程对等连接 Remote Peering Connection

**图**

![](/images/oracle-chunchun-relay/6d4ff50989e1d45b116995b6d18334ab7aacd1c8.jpeg)

**前提条件**

1. 升级账户，免费无法订阅多区域, 无法建drg。
2. 不同区域vcn使用**不同**的cidr（就是网段），就是不要重叠防止冲突.

**订阅多区域**

看图点击管理区域 找到你想订阅的区去订阅（升级账户才可以）。

![](/images/oracle-chunchun-relay/507c4dd94be5b0e12a95b0744e60c9197350f87c.png)

**同账号多区域不需要看该隐藏**

不建议用，建议用套网方法2
跨租户跨区需要先设置下边两部后边都一样。
1.套账户1的区域a落地账户2的区域b,那么账户1也需要订阅区域b

2.需要配置策略
请求方租户：

```
Define tenancy Acceptor as <接收方租户的OCID>
Allow group Administrators to manage remote-peering-from in tenancy
Allow group Administrators to manage remote-peering-to in tenancy Acceptor
```

接收方租户：

```
Define tenancy Requestor as <发起方租户的OCID>
Define group RequestorGroup as <发起方管理员组的OCID>
Admit group RequestorGroup of tenancy Requestor to manage remote-peering-to in tenancy
```

每个区域创建网络，创建网络（vcn）不说了有需要请看前篇[甲骨文 云 玄龟开甲 建实例 看用量](https://linux.do/t/topic/2908065)

**建drg+rpc**

**A区域**点左上角菜单 找到网络->动态路由网关

![](/images/oracle-chunchun-relay/b609b8563908a666e92bd5ac29e165318fe2086e.png)

点创建 进入后填名称就好了

![](/images/oracle-chunchun-relay/b08d1507b9ce6d7a6e118c7e13dd92bf4694720a.png)

![](/images/oracle-chunchun-relay/8a535e915ec15ef63a81c4c401ad0f35dabd1f69.png)

建好网关点 附加 找到 vcn附加 点创建附加 起名字 关联创建好的vcn

![](/images/oracle-chunchun-relay/23162007379cc265c6b2e4885b8e19f8de176fb7.png)

![](/images/oracle-chunchun-relay/e648bd4186b33d5360e0a513103bd05b612da855.png)

附加vcn后往下找翻到 远程对等连接附加 点创建附加 填名字创建

![](/images/oracle-chunchun-relay/cf5b048c1bff6c6c6cadfd11395e0cc57a469228.png)

![](/images/oracle-chunchun-relay/6bfb176e2614f1da3170cee72903d28498da2265.png)

创建好了点对等连接的超链进去 复制ocid记录备用。

![](/images/oracle-chunchun-relay/231763431fd93bf64485c6ca490e7f24612b6a14.png)

![](/images/oracle-chunchun-relay/49f4b6c88bb10f0b303c628d26e0c12815dbe28f.png)

切换到**B区域**同样建立一个drg+rpc
**这里最后一步不同**
点击进入远程对等连接页面
点击右上角建立连接

![](/images/oracle-chunchun-relay/08da9bc19cd1b369a5e5ab524e9fe1e2c3fc692f.png)

区域选之前的**A区域**，远程对等连接OCID就是你记下的那个（找不到了回A区域再拿一遍） 点建立连接 等对等状态变绿就行了

![](/images/oracle-chunchun-relay/576f2e1f68770743db925240fb329a86631bbe2f.png)

下一步添加路由

**添加路由**

左上角菜单找到 网络->虚拟云网络 找到对应的vcn 点击路由表

![](/images/oracle-chunchun-relay/429545da7156a57b52886cda86c17819e39304a5.png)

点击路由规则 然后添加路由规则

![](/images/oracle-chunchun-relay/bc20a8b9833a81c8e5220ef97e51b08c2dab7551.png)

版本 根据自己实际选
目标类型: 动态路由网关
目的类型: cidr块
目的地cidr块: 选你**A区域**填的那个
目标动态路由网关: 选建的那个网关

![](/images/oracle-chunchun-relay/fcec0e56009ca876ed49759def2b9bfad6bef7a7.png)

然后切换到**B区域**同样添加指向**A区域**的路由

还需要去对应vcn的安全页对安全列表或网络安全组进行 增加入站规则 不明白的参考前篇[甲骨文 云 玄龟开甲 建实例 看用量](https://linux.do/t/topic/2908065)

### 2. 套网 套春川（A）落地圣何塞(B)的机器

两个方法都要升级账号(PAYG)
免费用户 方法1是卡drg 方法2是卡nat gateways
方法1和方法2的区别在于:

1. 方法1是属于甲骨文内网rpc
2. 方法2是甲骨文公网对公网，也是甲骨文网络。

两个方法哪个更稳定就只能佬们自测了。
延迟情况佬们自己试，正常两个方法和直连差不多。主要看稳定性和使用体验。

**甲骨文区间延迟参考**

甲骨文区间延迟参考：网络->区域间延迟。

![](/images/oracle-chunchun-relay/c6101507019dcc844af7b7d71c7367ebcf7cf66b.png)

#### 2.1 套网方法1

能不能跨租户由drg+rpc决定

**图**

![](/images/oracle-chunchun-relay/ad4326c995821c39449dc393a824cda8a566f570.jpeg)

前提条件：

1. 先完成上边的 drg+rpc 组网，之所以先组网是因为网络负载平衡器是**无法跨区域**。
2. 落地节点B(圣何塞)要有个挂了我们建的drg+rpc的vcn的机器

在A新增网络负载平衡器

**网络负载平衡**

选择 网络->网络负载平衡器 然后点击创建

![](/images/oracle-chunchun-relay/13f3333d1799782f56f139f145eead258bd52674.png)

1. 添加详细信息 名称: 随便 可见性类型: 默认的公共 允许ipv6地址分配：根据需求 这个开的话下边选择网络只能选到开了ip6的vcn 分配公共ip地址：临时就行， 根据自己需求 选择网络：选之前见了drg+rpc的 其他默认 点下一步

   ![](/images/oracle-chunchun-relay/e33868e552eb20dccf05a93eeb6cacb1017a4283.png)

   ![](/images/oracle-chunchun-relay/71a3e26788159871e387704d0624d5dc718dbba5.png)

2. 配置监听程序 名字：随便 流量类型：我选的tcp/udp 根据实际需求 ip协议：先加ip4的 超时时间：设置 其他默认 点下一步

   ![](/images/oracle-chunchun-relay/fec357b3de0f8602468ca48028c4912428bac91d.png)

   ![](/images/oracle-chunchun-relay/cf7ac518d3c47e146c73abbc5c262c875d84242d.png)

3. 选择后端(后端就是B区域的机器内网ip) 名字：随便 保留源ip: 关掉 关掉了才能通过ip加后端 健康检查：端口填正确 服务器启一个默认nginx就行 如果**不关注健康检查** 就开启失败时打开 其他默认

   ![](/images/oracle-chunchun-relay/0157f37b7d7e68f5f6bf05d83a79e8ee3c6d59f6.png)

   ![](/images/oracle-chunchun-relay/e0a4343a008765a9d84cd36d1f2721e097bc1f53.png)

   ![](/images/oracle-chunchun-relay/d798b9b95b617ab7cb6848fa48851dff04d98f46.png)

   ![](/images/oracle-chunchun-relay/5bded10cd00cca5d6970a1f8706c3d28f42b5567.png)

   ![](/images/oracle-chunchun-relay/4f3cdf75793459a20bca27692d0d5ef69c364d0e.png)
 直接点下一步然后点创建就完成了

安全列表记得放行你需要连的端口。

#### 2.2 套网方法2

该方法不需要drg+rpc,可直接新增NLB。
步骤参考2.1 ***在A新增网络负载平衡器***只有一处设置不同

**后端的IP写公网ip**

![](/images/oracle-chunchun-relay/36def715311412a95cf134a55df1c27e4cc3ca47.png)

另外就是vcn上的路由加路由规则

**添加路由规则到nat**

![](/images/oracle-chunchun-relay/5fed0d347e0e7aeaf21838ea6358515ef3802fcd.png)

### end!!

**PS:** 记得网络安全或安全列表的端口或网段的放行。实例还有iptables也得放行。

但是如果同一个账号这个10T的出站流量就减半了。
因为A区域出站去B区域，有出站，然后B区域回A区域也有出站。

情况说明 基于我自己的网络哈 每个人不同

![](/images/oracle-chunchun-relay/b510f620c44d3b3a70dc18f96706c91ca2997ac4.jpeg)

延迟在哪呢

如果A是春川 那就是在国际出口1这段大致70左右

如果B是圣何塞 那就是在国际出口2这段大致180左右

如果套A落地B 那么就是 国际出口1 加上 甲骨文A到B的120左右

所以总的差别不大，这样的目的是啥呢 就是为了甲骨文网络，觉得它应该稳定性很好。

为啥说觉得呢 因为我没测试。

到这吧 祝各位佬都能 玄龟开甲！

---

**相关阅读**

- [甲骨文 云 玄龟开甲 建实例 看用量](https://linux.do/t/topic/2908065)（同作者前一篇）
- [你的甲骨文速度太慢了 不方便做手工了 怎么办才能快一点呢？](https://linux.do/t/topic/2926393)（@1molchuan，本文思路来源）
