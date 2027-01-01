# 自己压网线，第一根白橙还是白绿？

先让两端脱离设备和 PoE 供电。家用直通跳线可选两端 B。金属触点朝上、线缆进线口朝自己，从左起排白橙、橙、白绿、蓝、白蓝、绿、白棕、棕。两头都按同一视角核对，再压线并用测线仪验证。

**[打开 RJ45 网线水晶头接线图](https://tools.joyingbox.com/rj45/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=rj45)**　逐芯对照 T568A、T568B 和测线仪灯序。

## 如何用自己的数据复核

自己做网线时，把两个插头分别按图摆正。每确认一根芯线就勾选一个位置。

选择两端标准会重置核对记录。通过勾选只能记录目视检查，压好后仍要实测。

## 先在纸上核对两端

| 线序 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T568A | 白绿 | 绿 | 白橙 | 蓝 | 白蓝 | 橙 | 白棕 | 棕 |
| T568B | 白橙 | 橙 | 白绿 | 蓝 | 白蓝 | 绿 | 白棕 | 棕 |

普通直通线两端选同一行。在墙面模块上接线时，按模块自身标注排列。

## 千兆网线为什么只能协商到百兆？

先确认两端设备和端口支持千兆，再检查八芯是否压到位。千兆双绞线以太网需要四对线工作。

[查阅这项工具的参考资料](https://www.flukenetworks.com/knowledge-base/application-or-standards-articles-copper/differences-between-wiring-codes-t568a-vs)

---

接下来可以试试　[PoE 交换机供电预算计算](tool-poe.md) · [IPv4 子网掩码计算器](tool-subnet.md) · [VLSM 子网划分规划器](tool-vlsm.md)

[网络工程指南](TOOLS.md#network) · [全部工具](TOOLS.md) · [产品问答](README.md)
