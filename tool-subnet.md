# 192.168.1.78/27 的网段怎么心算？

每段 32 个地址。78 落在 64 到 95 这一段，普通局域网可用尾号 65 至 94。网关也要占用一个可用地址。

**[打开 IPv4 子网掩码计算器](https://tools.joyingbox.com/subnet/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=subnet)**　CIDR 转掩码，查网络号与可用地址。

## 如何用自己的数据复核

输入一个 IPv4 地址，斜杠后填前缀长度或连续掩码。

用地址块大小对齐网络号，普通子网扣除网络和广播地址。

## /31 有两个地址都能用吗？

支持 RFC 3021 的点对点链路可用两个端点地址。不要照搬到普通多终端局域网。

[查阅这项工具的参考资料](https://www.rfc-editor.org/rfc/rfc3021)

---

接下来可以试试　[VLSM 子网划分规划器](tool-vlsm.md) · [RJ45 网线水晶头接线图](tool-rj45.md) · [PoE 交换机供电预算计算](tool-poe.md)

[网络工程指南](TOOLS.md#network) · [全部工具](TOOLS.md) · [产品问答](README.md)
