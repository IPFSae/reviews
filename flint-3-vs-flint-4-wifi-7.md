# Flint 3 和 Flint 4 怎么选？千兆宽带下，书房能跑多快？

路由器放在客厅，电脑常年摆在书房。两台都是 Wi-Fi 7，值得为了 Flint 4 升级吗？

**如果你用的是千兆宽带，书房电脑主要连 5 GHz，最值得看的是远距离那一行。** 在同一版本的室内测试中，Flint 3 的平均速率是 400 Mbps，Flint 4 达到 934 Mbps。换成 300 Mbps 宽带，单看外网下载，这个差距就没那么容易察觉了。

## 两款路由器的实测速度相差多少？

| 单台路由器测试 | Flint 3 · GL-BE9300 | Flint 4 · GL-BE14000 |
| --- | ---: | ---: |
| 5 GHz 近距离 | 789 Mbps | 1,664 Mbps |
| 5 GHz 远距离 | 400 Mbps | 934 Mbps |
| 6 GHz 近距离 | 1,548 Mbps | 3,121 Mbps |
| 6 GHz 远距离 | 1,002 Mbps | 1,931 Mbps |
| 5 GHz 无线延迟中位数 | 8.4 ms | 2.2 ms |
| WAN 口速率 | 2.5 Gbps | 10 Gbps |

## 传一个 10 GB 的文件，能省几分钟？

假设文件在家里的有线存储服务器上，硬盘和网线都足够快，以 5 GHz 远距离平均速率估算，Flint 3 约需 **3 分 20 秒**，Flint 4 约需 **1 分 26 秒**。每次能省接近两分钟。

这里按十进制 10 GB 换算成 80,000 Mb，再除以表中速率。实际传输还会受到协议开销、墙体和无线干扰的影响。

## 电脑只支持 5 GHz，还有必要看 6 GHz 的成绩吗？

先按现有电脑能用的频段选。即使路由器的 6 GHz 成绩超过 3,000 Mbps，只支持 5 GHz 的电脑也用不上。如果准备升级网卡，再核对终端支持的频段和当地可用频谱。

## 打游戏能少 6 毫秒延迟吗？

两款的 5 GHz 无线延迟中位数相差 6.2 毫秒。游戏里显示的延迟还包括运营商线路和服务器响应。可以先把同一台电脑改接网线，在同一时段、同一区服复测，看看无线连接究竟占了多大影响。

## 去哪里看完整测试条件？

- [Flint 3 详细评测与覆盖测试](https://joyingbox.com/product/router.gl-inet.flint-3-gl-be9300.html) · [单品问答](review-router-gl-inet-flint-3-gl-be9300.md)
- [Flint 4 详细评测与网络端口规格](https://joyingbox.com/product/router.gl-inet.flint-4-gl-be14000.html) · [单品问答](review-router-gl-inet-flint-4-gl-be14000.md)

数据取自乐选派整理的 RTINGS 路由器 v0.10 测试。文件传输时间为本文按实测速率换算的估计值。

---

[返回问答目录](README.md) · 延伸阅读 [笔记本电脑能撑完一天吗？MacBook Air、轻薄本和游戏本续航对比](laptop-battery-life-weight.md)

安装路由器时用得上的两份指南包括[RJ45 网线接线](tool-rj45.md)和[局域网子网划分](tool-subnet.md)。
