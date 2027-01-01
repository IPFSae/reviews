# 把 4K 120Hz 从 8bit 调到 10bit，数据量增加多少？

在相同 RGB 采样下，每像素从 24 位增加到 30 位，活动画面数据量增加 25%。实际接口还要容纳时序与链路编码开销。

**[打开 显示信号数据率计算](https://tools.joyingbox.com/video-link/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=video-link)**　按分辨率、刷新率、色深和色度采样估算。

## 如何用自己的数据复核

输入有效画面宽高、刷新率和每通道位数，按输出格式选择色度采样。

只计算活动像素数据。实际传输还受到消隐、编码、压缩及设备支持影响。

## 4:2:0 和 4:4:4 差多少？

在相同位深下，4:2:0 的平均有效像素数据量约为 4:4:4 的一半。

---

接下来可以试试　[刷新率与帧时间测试](tool-refresh.md)

[DIY 高级指南](TOOLS.md#pc-pro) · [全部工具](TOOLS.md) · [产品问答](README.md)
