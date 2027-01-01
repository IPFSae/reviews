# 为什么 240 Hz 屏幕偶尔感觉像掉帧？

240 Hz 每帧约 4.17 毫秒。分别在静止桌面和播放视频时采样，记下中位数与最慢一帧。平均值接近目标但偶发长帧，同样可能有顿挫感。

**[打开 刷新率与帧时间测试](https://tools.joyingbox.com/refresh/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=refresh)**　观察浏览器帧率、帧间隔和长帧波动。

## 如何用自己的数据复核

把窗口移到目标显示器，保持页面可见并开始采样。查看 5 秒内的平均帧率、帧间隔中位数和最慢一帧。

通过 requestAnimationFrame 相邻回调的时间差统计，平均帧率等于间隔数量除以总秒数。图上的高峰代表较长等待。

## 为什么 144 Hz 显示器只测出 60 帧？

浏览器限帧、节能模式、系统设置和负载都会影响回调频率。结果不能替代硬件仪器，也无法测量面板响应时间。

[查阅这项工具的参考资料](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame)

---

接下来可以试试　[鼠标点击延迟测试](tool-latency.md) · [屏幕坏点检测](tool-screen.md) · [灰阶与色彩渐变测试](tool-gradient.md)

[屏幕色彩指南](TOOLS.md#display) · [全部工具](TOOLS.md) · [产品问答](README.md)
