# 手柄摇杆松手后人物还在走，怎样检查漂移？

左右摇杆各推到四个方向再松手，不要碰桌面。分别记下中心偏移和游戏里的死区设置。换游戏前先比较同一手柄的有线与无线模式。

**[打开 游戏手柄按键与摇杆测试](https://tools.joyingbox.com/gamepad/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=gamepad)**　显示按键深度、双摇杆轨迹和静止偏移。

## 如何用自己的数据复核

连接手柄后按任意按键，再点击检测。松开摇杆看中心偏移，缓慢推满一圈观察坐标。

展示浏览器 Gamepad API 返回的按键值和坐标轴。前四轴按两对显示，非标准映射请以轴号为准。

## 摇杆中心有小数就代表漂移吗？

不同驱动的死区和量化方式会改变读数。静置观察持续偏移，再和游戏内的实际移动对照，网页无法直接读取固件参数。

---

接下来可以试试　[键盘按键测试](tool-keyboard.md)

[鼠标键盘指南](TOOLS.md#input) · [全部工具](TOOLS.md) · [产品问答](README.md)
