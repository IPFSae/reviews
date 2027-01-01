# 修图屏切换 sRGB 后颜色变了，怎么对照？

固定显示器亮度和浏览器，分别记录标准与广色域模式下两列色样的区别。不要用同一张截图代替两次观察，截图无法保留面板自身的变化。

**[打开 显示器色域与色彩空间测试](https://tools.joyingbox.com/gamut/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=gamut)**　对照 sRGB、Display P3 与浏览器色域报告。

## 如何用自己的数据复核

把浏览器移到要测的屏幕，对照同色相两列色块，再切换显示器的标准与广色域模式。

左列使用 sRGB 原色，右列使用 Display P3 原色。系统色彩管理、浏览器和面板共同影响结果。

## 网页能测出 99% P3 或 Adobe RGB 吗？

不能。媒体查询只报告近似输出能力，CSS 支持某个色彩空间也不等于屏幕能还原它。覆盖率、色准和白点要用校色仪测量。

[查阅这项工具的参考资料](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/%40media/color-gamut)

---

接下来可以试试　[灰阶与色彩渐变测试](tool-gradient.md) · [屏幕坏点检测](tool-screen.md) · [刷新率与帧时间测试](tool-refresh.md)

[屏幕色彩指南](TOOLS.md#display) · [全部工具](TOOLS.md) · [产品问答](README.md)
