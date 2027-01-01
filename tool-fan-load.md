# 四把 0.3 A 风扇能不能接一个 1 A 插座？

合计 1.2 A，已经超过额定电流。不要直接接入。核对主板其他接口或独立供电控制器的规格，还要考虑启动电流。

**[打开 主板风扇接口负载计算](https://tools.joyingbox.com/fan-load/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=fan-load)**　核算分线器总电流与接口额定限制。

## 如何用自己的数据复核

查对应风扇座的电流和功率上限，按风扇电机铭牌或厂商最大电流分组填写。

以 12 V 风扇为例。被动分线器不会增加供电能力，启动电流和调速方式需要另查。

## 用一分三线能显示三把转速吗？

常见分线器只回传其中一路转速，其他风扇是否运转需单独检查。

[查阅这项工具的参考资料](https://cdn.noctua.at/media/Noctua_PWM_specifications_white_paper.pdf)

---

接下来可以试试　[ARGB 与 RGB 灯效负载计算](tool-rgb-load.md)

[DIY 进阶指南](TOOLS.md#pc-upgrade) · [全部工具](TOOLS.md) · [产品问答](README.md)
