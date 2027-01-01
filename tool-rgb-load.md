# 两条灯带接一个 5V ARGB 接口，功率怎么算？

两条分别为 5 W 和 7 W，合计 12 W，折合 2.4 A。若接口标为 3 A，理论余量为 0.6 A。接线前另查针脚、协议和灯珠数限制。

**[打开 ARGB 与 RGB 灯效负载计算](https://tools.joyingbox.com/rgb-load/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=rgb-load)**　分开计算 5V 灯效和 12V 灯带电流。

## 如何用自己的数据复核

选择主板接口电压和灯具电压，再填每组灯效的额定输入功率与数量。

电压不同将停止计算。即使电压相同也必须核对协议、脚位、单口灯珠数和总限额。

## 灯带标着每米功率怎么输入？

先乘实际长度，得到一整条的最大功率，再输入相同灯带数量。

[查阅这项工具的参考资料](https://download.msi.com/archive/mnu_exe/mb/MAGB650TOMAHAWKWIFI.pdf#page=47)

---

接下来可以试试　[电脑主板接口与针脚定义图鉴](tool-pinout.md)

[DIY 进阶指南](TOOLS.md#pc-upgrade) · [全部工具](TOOLS.md) · [产品问答](README.md)
