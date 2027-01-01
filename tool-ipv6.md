# 怎样判断两个 IPv6 地址是否在同一 /64？

比较 2001:db8:10:20::8 和 2001:db8:10:21::8。两者第 4 组不同，因此 /64 前缀不同。再改为 /48，观察结果怎样变化。

**[打开 IPv6 压缩展开与前缀计算](https://tools.joyingbox.com/ipv6/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=ipv6)**　对照八组十六进制和网络前缀。

## 如何用自己的数据复核

输入纯十六进制地址，附加斜杠和前缀长度。

省略每组前导零，按最长连续零组压缩。等长时取左侧，单个零组不缩写。

## /56 能分成多少个 /64 前缀？

相差 8 位，共有 256 种取值。

[查阅这项工具的参考资料](https://www.rfc-editor.org/rfc/rfc5952)

---

接下来可以试试　[IPv4 子网掩码计算器](tool-subnet.md)

[网络工程指南](TOOLS.md#network) · [全部工具](TOOLS.md) · [产品问答](README.md)
