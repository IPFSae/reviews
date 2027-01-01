# 一份清单里有 A12、a12 和重复空行，应该保留几条？

先仅删空行，检查两种大小写是不是独立型号。若确认同款才启用忽略大小写，再检查保留的是哪条记录。

**[打开 文本按行去重](https://tools.joyingbox.com/dedupe/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=dedupe)**　去空行、忽略大小写并统计重复数量。

## 如何用自己的数据复核

每行放一条记录，按需清理首尾空白或忽略英文大小写，保留首次出现的顺序。

比较的是清理后的整行，大小写不敏感时仍输出第一条的原始大小写。

## 整理型号时如何保留原有排序？

按首次出现保留即可。例如 A、B、A 会输出 A、B。型号大小写有含义时不要开启忽略大小写。

---

接下来可以试试　[文本差异对比](tool-diff.md)

[文本数据指南](TOOLS.md#text) · [全部工具](TOOLS.md) · [产品问答](README.md)
