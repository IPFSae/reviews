# 中文标题混入英文和数字，怎么判断是否超限？

试试输入“键盘A12”。不含引号时有 5 个字符，按 UTF-8 为 9 字节。再加一个空格，观察字符和字节分别增加多少。

**[打开 中英文字数统计](https://tools.joyingbox.com/count/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=count)**　分开统计汉字、英文词、字符和字节数。

## 如何用自己的数据复核

输入中英文混排文稿，查看含空格、不含空格的字符量和 UTF-8 字节。

字符按 Unicode 码点计数，英文词按连续英文字母及内部连字符或撇号统计。

## 为什么一个表情占多个字符？

组合表情可能由多个码点构成。接口若限制字节，应关注 UTF-8 结果，不能直接按肉眼看到的字数计算。

---

接下来可以试试　[文本差异对比](tool-diff.md)

[文本数据指南](TOOLS.md#text) · [全部工具](TOOLS.md) · [产品问答](README.md)
