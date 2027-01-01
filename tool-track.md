# 鼠标画圆时突然跳了一段，怎样排查？

固定鼠标移动速度，把轨迹分成顺时针、逆时针和慢速斜线三组。标记跳点位置，再把鼠标垫转半圈。观察异常是否跟着垫面移动。

**[打开 鼠标移动轨迹测试](https://tools.joyingbox.com/track/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=track)**　画直线和圆弧，回看跳点并保存轨迹。

## 如何用自己的数据复核

按住主键划线，松开后再次绘制，按需要清空或导出当前画布。

统计本轮路径长度、事件点数和最大相邻距离，单位为网页 CSS 像素。

## 快速甩鼠出现直线是传感器丢帧吗？

系统加速、网页采样和移动速度都可能扩大点间距。固定速度、鼠标垫和缩放后再比较，离开画布也会影响结果。

---

接下来可以试试　[鼠标回报率在线测试](tool-poll.md) · [鼠标按键与双击测试](tool-mouse.md) · [鼠标点击延迟测试](tool-latency.md)

[鼠标键盘指南](TOOLS.md#input) · [全部工具](TOOLS.md) · [产品问答](README.md)
