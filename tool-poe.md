# 8 个 AP 加 6 台摄像头，240 W 交换机够吗？

每个 AP 分配 18 W，每台摄像头分配 10 W，总共 204 W。若预留 20%，240 W 的预算只剩 192 W，差 12 W。还需确认供电口数量和单口规格。

**[打开 PoE 交换机供电预算计算](https://tools.joyingbox.com/poe/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=poe)**　同时检查总功率、单口限制和端口数。

## 如何用自己的数据复核

按供电端口分配值分别输入 AP 与摄像头的数量和功率。

总预算扣掉预留百分比，单口限制与总额分开比较。

## 交换机整机功耗就是可用 PoE 功率吗？

应使用数据表的 PoE 供电预算。整机功耗还包括交换机自身用电。

[查阅这项工具的参考资料](https://www.cisco.com/c/dam/en/us/solutions/collateral/workforce-experience/digital-building/digital-building-design-guidelines.pdf#page=12)

---

接下来可以试试　[RJ45 网线水晶头接线图](tool-rj45.md) · [IPv4 子网掩码计算器](tool-subnet.md) · [VLSM 子网划分规划器](tool-vlsm.md)

[网络工程指南](TOOLS.md#network) · [全部工具](TOOLS.md) · [产品问答](README.md)
