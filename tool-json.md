# 配置只有一行，怎么快速找到少掉的逗号？

先看报错的列号，再检查它前面一个值的结尾。修改后重新格式化，确认数组和对象的层级，最后核对原有长编号有没有变化。

**[打开 JSON 格式化与校验](https://tools.joyingbox.com/json/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=json)**　定位语法错误，缩进或压缩 JSON。

## 如何用自己的数据复核

粘贴标准 JSON，选择缩进空格数或单行压缩。出现错误时查看行列提示。

只调整字符串外的排版，保留数字字面量，不适用于带注释的配置文件。

## 怎样避免长整数格式化后丢精度？

工具对合法源文本做格式变换，不把订单号转换成浮点数再写回。原始数据已被舍入时无法补回。

---

接下来可以试试　[文本差异对比](tool-diff.md)

[文本数据指南](TOOLS.md#text) · [全部工具](TOOLS.md) · [产品问答](README.md)
