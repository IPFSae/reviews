# 每月 99.95% 可用性，已经停机 10 分钟还剩多少？

按 30 天计共 43200 分钟。允许停机 21.6 分钟，扣掉已用 10 分钟，剩 11 分 36 秒。记录统计口径，避免重复计算重叠时段。

**[打开 网络 SLA 可用性计算器](https://tools.joyingbox.com/sla/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=sla)**　按月或全年换算允许停机分钟数。

## 如何用自己的数据复核

输入计划统计天数、可用率目标与已经累计的停机分钟。

目标停机预算等于统计周期乘以不可用率。是否排除维护要按实际约定。

## 两条链路同时中断如何统计？

若考核的是同一服务，重叠的不可用时段取并集，避免重复累计。

---

接下来可以试试　[办公室网络带宽估算](tool-uplink.md)

[网络工程指南](TOOLS.md#network) · [全部工具](TOOLS.md) · [产品问答](README.md)
