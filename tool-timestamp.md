# 日志里两条记录差了几秒，怎么排除单位混用？

把 1700000000 按秒、1700000000000 按毫秒分别输入。它们对应同一时刻。把真实日志统一为同一时区和单位后再计算差值。

**[打开 Unix 时间戳转换](https://tools.joyingbox.com/timestamp/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=timestamp)**　秒与毫秒互转，对照本地、北京和 UTC。

## 如何用自己的数据复核

选择时间戳单位，输入数字，或者输入本地日期时间反向换算。

Unix 时间从 1970 年 1 月 1 日 UTC 零时开始计算。日期输入使用当前设备时区。

## 日志里的 10 位和 13 位时间戳有什么不同？

现代日期常见 10 位秒值和 13 位毫秒值，差 1000 倍。请以数据说明为准，跨境记录可同时核对 UTC。

---

接下来可以试试　[文本差异对比](tool-diff.md)

[文本数据指南](TOOLS.md#text) · [全部工具](TOOLS.md) · [产品问答](README.md)
