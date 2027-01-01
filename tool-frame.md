# 运动视频怎么选出人脸最清楚的一帧？

先定位动作停顿处。30 帧视频相邻帧约差 33 毫秒，向前向后各试两次。把导出的几张 PNG 放大到相同比例，比较眼睛和轮廓。

**[打开 视频截图提取](https://tools.joyingbox.com/frame/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=frame)**　逐段定位，按视频原尺寸导出单帧。

## 如何用自己的数据复核

选入浏览器能播放的本地视频，暂停在目标位置，按毫秒微调后保存 PNG。

使用视频解码后的显示宽高，时间跳转以实际可解码画面为准。

## 如何从运动视频中截出清楚的一帧？

在动作前暂停，微调时间找主体移动较慢的一刻。原始视频若有明显运动模糊，保存为 PNG 也无法恢复曝光期间缺失的细节。

---

接下来可以试试　[照片打印尺寸计算](tool-print.md)

[影音检测指南](TOOLS.md#av) · [全部工具](TOOLS.md) · [产品问答](README.md)
