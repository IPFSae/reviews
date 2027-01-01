# 鼠标点击延迟偶尔飙高，该先看哪项？

空闲时点二十次，再在有负载的页面环境复测。把中位数、较慢的 5% 和排队时间放在一起看。若只有尾部变差，先减少后台负载再重试。

**[打开 鼠标点击延迟测试](https://tools.joyingbox.com/latency/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=latency)**　统计按下事件到下一帧回调的等待时间。

## 如何用自己的数据复核

连续点击测试板至少十次，比较空闲和高负载时的中位数及第 95 百分位。

事件创建到处理程序的排队时间，与处理后等到动画回调的时间分开计算。

## 这是鼠标点击到屏幕发光的真实延迟吗？

浏览器看不到微动触发前的时间、USB 传输和面板发光。结果仅表示页面这一段等待，不能用于比较鼠标硬件标称延迟。

---

接下来可以试试　[刷新率与帧时间测试](tool-refresh.md) · [鼠标按键与双击测试](tool-mouse.md) · [鼠标移动轨迹测试](tool-track.md)

[鼠标键盘指南](TOOLS.md#input) · [全部工具](TOOLS.md) · [产品问答](README.md)
