# 一个 /24 怎么给 70、28 和 12 台终端分网段？

给每组增加一个网关，需求变成 71、29、13。依次放进 /25、/27、/28，共占用 176 个地址，剩下 80 个地址还要按边界规划。

**[打开 VLSM 子网划分规划器](https://tools.joyingbox.com/vlsm/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=vlsm)**　按多组主机需求分配不重叠的网段。

## 如何用自己的数据复核

填入母网段和各组所需可用地址数，保留原组号便于对照。

从大到小按二次幂边界分配。每组至少分到 /30，按普通局域网计算。

## 剩余地址数等于还能接入的机器数吗？

新划子网仍需考虑边界、网络号、广播和网关。

---

接下来可以试试　[IPv4 子网掩码计算器](tool-subnet.md) · [RJ45 网线水晶头接线图](tool-rj45.md) · [PoE 交换机供电预算计算](tool-poe.md)

[网络工程指南](TOOLS.md#network) · [全部工具](TOOLS.md) · [产品问答](README.md)
