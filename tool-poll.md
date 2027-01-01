# 鼠标从 500 Hz 换到 1000 Hz，怎么知道设置生效？

分别做三次同样幅度的快速画圈。看典型事件间隔是否从约 2 毫秒向 1 毫秒靠近，同时记录浏览器和连接方式。偶尔一个很高的瞬时读数参考价值有限。

**[打开 鼠标回报率在线测试](https://tools.joyingbox.com/poll/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=poll)**　估算移动事件 Hz，查看间隔分布。

## 如何用自己的数据复核

点开始，在测试区连续快速画圈 5 秒，比较有线、无线和不同回报率设置。

优先采集原始指针更新及合并事件，按首末时间差估算每秒事件数。

## 怎样公平比较 125、500 和 1000 Hz 档位？

保持同一台电脑、同一浏览器和相近移动速度。每档连续画圈三次，关注典型间隔和长间隔是否一起变化，避免只截取最高的瞬时读数。

[查阅这项工具的参考资料](https://developer.mozilla.org/en-US/docs/Web/API/PointerEvent/getCoalescedEvents)

---

接下来可以试试　[鼠标移动轨迹测试](tool-track.md) · [鼠标按键与双击测试](tool-mouse.md) · [鼠标点击延迟测试](tool-latency.md)

[鼠标键盘指南](TOOLS.md#input) · [全部工具](TOOLS.md) · [产品问答](README.md)
