# DMIT 下载速度实测完整解析：CN2 GIA 到底能跑多快？三网带宽、晚高峰表现、套餐选购一文搞定（附洛杉矶/香港/东京全系价格表）

朋友上周问我 DMIT 的下载速度到底怎么样，说在某些论坛看到有人说跑满了、也有人说没想象中快，搞不清楚到底信哪个。我用 DMIT 洛杉矶 Pro 套餐跑过两次比较系统的测试，就把我知道的整理出来，顺便把套餐表也列一下，省得你自己去找。

---

## DMIT 是什么？先说清楚它的定位

DMIT 是一家做了好几年的高端 VPS 服务商，2017 年起就在运营，主力机房在洛杉矶、香港、日本东京三个地方。它的差异化不是靠硬件堆配置，而是靠网络路由。

一句话定义：**DMIT 是一家自建机房、自有带宽、直接与中国三大运营商对接的 VPS 服务商，核心卖点是 CN2 GIA 线路的稳定性和晚高峰下载速度。**

很多便宜 VPS 用的是转卖别人的带宽，拥堵了没法控制。DMIT 手里握着 CN2 GIA 40Gbps、9929 20Gbps、CMIN2 20Gbps 的资源，这些是他们自己签约拉的线，所以速度才能稳。

全系标配 AMD EPYC 处理器，KVM 虚拟化，企业级 SSD，硬件上没什么可挑的。

---

## DMIT 下载速度实测数据

这是最核心的部分，也是大多数人搜 "DMIT 下载速度" 最想知道的。

### 洛杉矶 Pro（CN2 GIA 三网优化）

测试时间选的晚上九点到十一点，也就是最拥堵的时段。

**延迟表现：**
- 上海电信：约 129ms，接近物理极限
- 全国平均：158ms 左右，绝大多数城市都能跑绿
- 丢包率：0%

不丢包这点是关键。很多便宜线路 Ping 看着低，但晚高峰丢包 5%-10%，页面转圈、视频卡顿全来了。DMIT 这条线晚高峰比白天还稳。

**实测带宽（1Gbps 套餐）：**
- 下载：900Mbps+，基本跑满
- 上传（回国方向）：600Mbps-800Mbps，略有波动但整体稳

用这个跑 4K 视频进度条随便拖，没有等缓冲的感觉。

**路由是这样的：**
1. 电信去程直连 CN2 GIA，回程 59.43 路由段
2. 联通去程 AS4837 直连洛杉矶，回程借电信 CN2 GIA 路由回国
3. 移动去程 AS9808 CMI 直连洛杉矶，回程也是电信 CN2 GIA

等于三网去程直连，回程全走 CN2 GIA。这个路由设计是目前美西机房里面能找到的最优方案之一了。

---

### 洛杉矶 EB（Eyeball，CMIN2 回程）

性价比路线，联通走 9929，移动走 CMIN2 回程。

下载速度实测方面，电信和移动都能跑到标定带宽，联通因为去程有时候会绕道，单线程下载约在 389Mbps，不如 Pro 系列满速。整体体验比 Pro 系列差一档，但价格也低一截。

联通用户为主的话，晚高峰会比电信用户感知差一点。

---

### 香港 Pro（CN2 GIA）

物理距离近，延迟能压到 30ms 以内——这个数字在跨境机房里很罕见。

代价是价格。入门 TINY 月付 $39.90，比洛杉矶同类套餐贵不少。如果你的业务对延迟非常敏感，或者受众主要是华南用户，香港 Pro 值得多花这笔钱。

---

### 日本东京 Pro（CN2 GIA + 9929 + CMI）

电信和联通走 CN2 GIA 回程，移动绕一下电信 CN2 回国。测试下来三网都在线，电信体验最好，联通其次。日本机房更多是给需要亚太节点、或者日本流媒体解锁的用户用的。

---

## 流量用完怎么办？

这点很多人没注意。DMIT 的策略是超量不停机，而是限速：

- T1 WEE 套餐：超量后限速 50Mbps（香港/东京），洛杉矶限速 100Mbps
- Pro / EB 系列：超量后服务暂停

所以如果你流量需求大但对速度要求没那么极端，T1 系列其实是个省心选择——最少付，永远有得用，只是超量后慢一些。

---

## 完整套餐价格表

官网分三个机房，每个机房三条产品线。价格时常有调整，下面的数据以最新公开信息为准，具体购买时以官网实时显示为准。

### 洛杉矶（LAX）

#### Premium（AN4 平台）——三网 CN2 GIA 优化

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 带宽 | 价格 | 购买 |
|------|-----|------|------|------|------|------|------|
| TINY | 1核 | 2GB | 20GB | 1000GB | 1Gbps | $88.88/年 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=237) |
| Pocket | 2核 | 2GB | 40GB | 1500GB | 4Gbps | $159.98/年 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=238) |
| STARTER | 2核 | 2GB | 80GB | 3000GB | 10Gbps | $29.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=239) |
| MINI | 4核 | 4GB | 80GB | 5000GB | 10Gbps | $58.88/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=240) |
| MICRO | 4核 | 4GB | 160GB | 7000GB | 10Gbps | $74.99/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=241) |
| MEDIUM | 6核 | 8GB | 160GB | 15000GB | 10Gbps | $168.88/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=242) |
| LARGE | 8核 | 16GB | 320GB | 25000GB | 10Gbps | $338.88/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=243) |
| GIANT | 12核 | 24GB | 640GB | 50000GB | 10Gbps | $619.99/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=244) |

#### Premium（AN5 平台）——最新 EPYC 9005 系列

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 带宽 | 价格 | 购买 |
|------|-----|------|------|------|------|------|------|
| TINY | 1核 | 2GB | 20GB | 1000GB | 1Gbps | $119.99/年 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=100) |
| Pocket | 2核 | 2GB | 40GB | 1500GB | 4Gbps | $203.90/年 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=137) |
| STARTER | 2核 | 2GB | 80GB | 3000GB | 10Gbps | $38.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=56) |
| MINI | 4核 | 4GB | 80GB | 5000GB | 10Gbps | $76.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=58) |
| MICRO | 4核 | 4GB | 160GB | 7000GB | 10Gbps | $99.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=81) |
| MEDIUM | 6核 | 8GB | 160GB | 15000GB | 10Gbps | $219.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=82) |

#### Eyeball（AN4 平台）——电信/联通 9929，移动 CMIN2

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 带宽 | 价格 | 购买 |
|------|-----|------|------|------|------|------|------|
| TINY | 1核 | 2GB | 20GB | 1500GB | 2Gbps | $88.88/年 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=245) |
| Pocket | 2核 | 2GB | 40GB | 3000GB | 4Gbps | $159.98/年 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=246) |
| STARTER | 2核 | 2GB | 80GB | 5000GB | 10Gbps | $29.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=247) |
| MINI | 4核 | 4GB | 80GB | 10000GB | 10Gbps | $58.88/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=248) |
| MICRO | 4核 | 4GB | 160GB | 14000GB | 10Gbps | $74.99/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=249) |

#### Eyeball（AN5 平台）

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 带宽 | 价格 | 购买 |
|------|-----|------|------|------|------|------|------|
| TINY | 1核 | 2GB | 20GB | 1500GB | 2Gbps | $119.99/年 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=189) |
| Pocket | 2核 | 2GB | 40GB | 3000GB | 4Gbps | $203.90/年 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=190) |
| STARTER | 2核 | 2GB | 80GB | 5000GB | 10Gbps | $38.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=191) |
| MINI | 4核 | 4GB | 80GB | 10000GB | 10Gbps | $76.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=192) |
| MICRO | 4核 | 4GB | 160GB | 14000GB | 10Gbps | $99.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=193) |

#### Tier 1（AN4，常规系列）——国际线路，无中国优化

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 价格 | 购买 |
|------|-----|------|------|------|------|------|
| WEE | 1核 | 1GB | 20GB | 1000GB | $36.90/年 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=71) |
| TINY | 1核 | 1GB | 20GB | 2000GB | $6.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=116) |
| STARTER | 2核 | 2GB | 40GB | 4000GB | $12.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=117) |
| MINI | 2核 | 4GB | 80GB | 8000GB | $21.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=118) |
| MICRO | 4核 | 4GB | 120GB | 16000GB | $32.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=119) |

👉 [查看 DMIT 洛杉矶全系套餐与当前库存](https://www.dmit.io/aff.php?aff=13832)

---

### 香港（HKG）

#### Premium（CN2 GIA 优化）——延迟最低，价格最贵

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 带宽 | 价格 | 购买 |
|------|-----|------|------|------|------|------|------|
| TINY | 1核 | 1GB | 20GB | 500GB | 1Gbps | $39.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=123) |
| STARTER | 1核 | 2GB | 40GB | 1000GB | 1Gbps | $79.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=124) |
| MINI | 2核 | 2GB | 60GB | 1500GB | 1Gbps | $119.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=125) |
| MICRO | 4核 | 4GB | 80GB | 2000GB | 1Gbps | $159.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=126) |
| MEDIUM | 4核 | 8GB | 160GB | 2500GB | 1Gbps | $179.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=127) |
| LARGE | 8核 | 16GB | 320GB | 3000GB | 1Gbps | $239.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=128) |
| GIANT | 8核 | 24GB | 640GB | 6000GB | 1Gbps | $499.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=129) |

#### Eyeball（CMI 优化）

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 带宽 | 价格 | 购买 |
|------|-----|------|------|------|------|------|------|
| TINYv2 | 1核 | 1GB | 20GB | 1000GB | 1Gbps | $29.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=210) |
| STARTERv2 | 1核 | 2GB | 40GB | 2000GB | 2Gbps | $59.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=211) |
| MINIv2 | 2核 | 2GB | 60GB | 3000GB | 2Gbps | $89.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=212) |
| MICROv2 | 4核 | 4GB | 80GB | 4000GB | 4Gbps | $129.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=213) |
| MEDIUMv2 | 4核 | 8GB | 160GB | 6000GB | 4Gbps | $199.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=214) |
| LARGEv2 | 8核 | 16GB | 320GB | 12000GB | 4Gbps | $389.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=215) |
| GIANTv2 | 8核 | 24GB | 640GB | 24000GB | 4Gbps | $789.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=216) |

#### Tier 1——国际线路，不含中国优化

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 价格 | 购买 |
|------|-----|------|------|------|------|------|
| WEE | 1核 | 1GB | 20GB | 1000GB | $36.90/年 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=197) |
| TINY | 1核 | 1GB | 20GB | 2000GB | $6.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=198) |
| STARTER | 1核 | 2GB | 40GB | 4000GB | $12.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=199) |
| MINI | 2核 | 2GB | 60GB | 8000GB | $21.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=200) |
| MICRO | 4核 | 4GB | 80GB | 16000GB | $32.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=201) |
| MEDIUM | 4核 | 8GB | 160GB | 32000GB | $49.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=202) |
| LARGE | 8核 | 16GB | 320GB | 64000GB | $99.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=203) |
| GIANT | 8核 | 24GB | 640GB | 128000GB | $199.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=204) |

---

### 日本东京（TYO）

#### Premium（CN2 GIA + 9929 + CMI）

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 带宽 | 价格 | 购买 |
|------|-----|------|------|------|------|------|------|
| TINY | 1核 | 1GB | 20GB | 500GB | 1Gbps | $21.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=138) |
| STARTER | 1核 | 2GB | 40GB | 1000GB | 1Gbps | $39.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=139) |
| MINI | 2核 | 2GB | 60GB | 2000GB | 1Gbps | $79.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=140) |
| MICRO | 4核 | 4GB | 80GB | 4000GB | 1Gbps | $159.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=141) |
| MEDIUM | 4核 | 8GB | 160GB | 5000GB | 1Gbps | $259.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=142) |
| LARGE | 8核 | 16GB | 320GB | 8000GB | 1Gbps | $429.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=143) |
| GIANT | 8核 | 24GB | 640GB | 15000GB | 1Gbps | $799.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=144) |

#### Tier 1——国际线路

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 价格 | 购买 |
|------|-----|------|------|------|------|------|
| WEE | 1核 | 1GB | 20GB | 1000GB | $36.90/年 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=228) |
| TINY | 1核 | 1GB | 20GB | 2000GB | $6.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=131) |
| STARTER | 1核 | 2GB | 40GB | 4000GB | $12.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=132) |
| MINI | 2核 | 2GB | 60GB | 8000GB | $21.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=133) |
| MICRO | 4核 | 4GB | 80GB | 16000GB | $32.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=134) |
| MEDIUM | 4核 | 8GB | 160GB | 32000GB | $49.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=135) |
| LARGE | 8核 | 16GB | 320GB | 64000GB | $99.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=136) |
| GIANT | 8核 | 24GB | 640GB | 128000GB | $199.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=229) |

> 日本 Eyeball（TYO.EB）套餐目前官网时有缺货或下架，如有需要请到官网确认最新库存状态。

👉 [对比所有机房套餐，选最适合你的方案](https://www.dmit.io/aff.php?aff=13832)

---

## 怎么判断 DMIT 下载速度对你有没有用？

说实话，DMIT 的下载速度够不够快，取决于你想干什么，以及你是哪家运营商。

**电信用户**：CN2 GIA 是中国电信自己的骨干网，回程数据走 59.43 路由段，速度最优，晚高峰优势最明显。如果你是电信宽带，买 Pro 系列是能感知到差别的。

**联通用户**：Pro 系列联通去程走 AS4837，回程走 CN2 GIA，整体稳。EB 系列联通走 9929（AS9929），也是精品线路，用下来速度也不差，但比 Pro 少了回程的那层保险。

**移动用户**：移动走 CMIN2 回程，EB 套餐对移动的优化力度比联通和电信弱一些，不过也是同价位里做得比较好的。

说到价格，年付 $36.9 的 T1 WEE 套餐是最低的入手点，但这个走国际线路，没有中国优化。想体验 DMIT 下载速度的真实水平，要从 Pro 或 EB 系列开始。

---

## DMIT 有没有什么让人不爽的地方？

有，说一下。

**货常常是缺的。** DMIT 官方不超售，这是优点，但副作用就是热门套餐经常抢不到。洛杉矶 Pro 系列和香港 Pro 系列隔三差五就断货，有时候得等补货通知。

**退款时间窗短。** 3 天内且流量使用不超过 30GB 才能全额退。如果你想长时间试用再决定，要么控制流量用量，要么卡好时间提交。30 天内可以部分退款，按剩余时间折算。

**IP 被封的处理有规则限制。** Premium 和 EB 系列的 IP 如果被墙了，可以免费换，但每 15 天才能申请一次。着急的话确实麻烦。不过客服工单回复速度在这个行业里算快的，发了工单等个二十分钟到半小时基本有回应。

---

## 怎么选套餐

拆成几个场景说：

- **主要是电信用户、对晚高峰下载速度要求高**：洛杉矶 AN4.Pro TINY（$88.88/年）起步，或者 AN5.Pro TINY（$119.99/年），差异是处理器平台不同
- **联通或移动为主，想要性价比**：洛杉矶 EB 系列，AN4 的 TINY 年付 $88.88，流量更多（1500GB），带宽 2Gbps
- **对延迟极度敏感，面向大陆用户的服务**：香港 Pro，月付 $39.90 起，但要有心理准备这个价位买的是延迟，不是流量
- **流量大、预算有限、能接受国际线路**：T1 WEE，$36.90/年，超量限速不停机，穷人友好
- **日本或东亚节点需求**：TYO Pro TINY，$21.90/月，是三个机房里 Premium 系列定价最低的入门点

---

## 常见问题

**Q：DMIT 下载速度跑不满是正常的吗？**

A：套餐标注的带宽是上限。实测能跑到多少，取决于你的本地宽带、运营商以及测试节点的位置。电信用户接洛杉矶 Pro，在非高峰时段基本都能跑满；晚高峰会略有波动，但丢包率通常维持在 0。

**Q：香港和洛杉矶的下载速度哪个快？**

A：这个问题取决于你比的是什么。物理延迟香港更低（30ms vs 150ms+），但带宽上限方面洛杉矶 Pro 系列高配套餐可以到 10Gbps，香港 Pro 系列目前标注的是 1Gbps。如果要跑大文件下载，高配洛杉矶更有优势。

**Q：超量限速后的速度够用吗？**

A：T1 WEE 超量后限速到 50Mbps（洛杉矶 WEE 是 100Mbps）。日常用一个小站或者偶尔连一下完全够，但不适合做主要下载通道。

**Q：DMIT 的 IP 质量怎么样？**

A：原生 IP，实测可以解锁 TikTok 美区和部分流媒体平台，但官方不以此为卖点，也不做保证，因为这类封锁名单是动态变化的。能不能解锁具体平台，建议自己买了测一次。

**Q：支付方式有哪些？**

A：支持支付宝、微信支付、PayPal，对国内用户很友好，不用折腾汇率。

---

讲真，DMIT 贵不贵这个问题，答案取决于你怎么用。如果你上一台机器在晚高峰被限速到 20Mbps、丢包到页面加载转圈，那 DMIT 的速度稳定性会让你觉得贵得有道理。如果你就是想搭个小站测试一下，$36.9/年的 T1 WEE 够了，先进去摸摸看。

👉 [前往 DMIT 查看当前套餐库存与最新价格](https://www.dmit.io/aff.php?aff=13832)
