# 机箱前面板线插错了，怎么找到开机、复位和指示灯针脚？

先关机断电，找准确型号的主板手册和 1 脚标记。以微星 MAG B650 TOMAHAWK WIFI 的 JFP1 为例，6 和 8 是开机开关，5 和 7 是复位。其他主板应逐一核对。

**[打开 电脑主板接口与针脚定义图鉴](https://tools.joyingbox.com/pinout/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=pinout)**　按脚号查开关、USB、风扇、供电与灯效。

## 如何用自己的数据复核

选择接口，再点脚号查看信号定义。先读视角说明和适用型号，按板上 1 脚标识核对。

关机并切断供电后再接线。图示用于识别接口，实际接线以手中主板、电源和设备手册为准。

## 按连接器查手册

下表按设备端定义索引，不是电源模组线的接线表。

| 接口与手册 | 核对重点 |
| --- | --- |
| [JFP1 · 开机与前面板](https://download.msi.com/archive/mnu_exe/mb/MAGB650TOMAHAWKWIFI.pdf#page=36) | 微星示例，开机键接 6 和 8，复位键接 5 和 7。面板灯有极性。 |
| [JAUD1 · 前置 HD AUDIO](https://download.msi.com/archive/mnu_exe/mb/MAGB650TOMAHAWKWIFI.pdf#page=36) | 微星示例。请确认前置音频插头为 HD AUDIO。 |
| [JUSB · USB 2.0 双口](https://download.msi.com/archive/mnu_exe/mb/MAGB650TOMAHAWKWIFI.pdf#page=40) | 微星示例。第 9 脚缺针，与前置音频位置不同。 |
| [JUSB · USB 3.2 Gen 1 前置 19 针](https://download.msi.com/archive/mnu_exe/mb/MAGB650TOMAHAWKWIFI.pdf#page=39) | 两排采用回绕编号，不能照搬 USB 2.0 的奇偶排顺序。 |
| [CPU_FAN · PWM 四针](https://download.msi.com/archive/mnu_exe/mb/MAGB650TOMAHAWKWIFI.pdf#page=42) | 核对风扇座的导向槽和额定电流。 |
| [SYS_FAN · DC 模式](https://download.msi.com/archive/mnu_exe/mb/MAGB650TOMAHAWKWIFI.pdf#page=42) | 三针风扇使用前 3 脚。第四脚在此 DC 模式示例中未使用。 |
| [PUMP_FAN · PWM 水泵](https://download.msi.com/archive/mnu_exe/mb/MAGB650TOMAHAWKWIFI.pdf#page=42) | 仅示例板 PWM 模式。部分水泵单独取电，不能按名称推断功率上限。 |
| [JARGB_V2 · 5V ARGB](https://download.msi.com/archive/mnu_exe/mb/MAGB650TOMAHAWKWIFI.pdf#page=47) | 第 3 位为空。禁止接入 12 V 灯效口。 |
| [JRGB · 12V RGB](https://download.msi.com/archive/mnu_exe/mb/MAGB650TOMAHAWKWIFI.pdf#page=46) | 连续四针。这里的 G 是绿色通道，与 GND 不同。 |
| [JTPM1 · SPI TPM 12 位](https://download.msi.com/archive/mnu_exe/mb/MAGB650TOMAHAWKWIFI.pdf#page=41) | 微星示例。TPM 接口厂商差异很大，需核对主板版本和模块。 |
| [ATX_PWR · 主板 24 针](https://download.msi.com/archive/mnu_exe/mb/MAGB650TOMAHAWKWIFI.pdf#page=37) | 主板侧 ATX 接口。保留位不作为可用供电。 |
| [CPU_PWR · EPS 8 针](https://download.msi.com/archive/mnu_exe/mb/MAGB650TOMAHAWKWIFI.pdf#page=37) | 处理器供电。不可与显卡 6+2 针互换。 |
| [CPU · ATX12V 4 针](https://cdrdv2-public.intel.com/613768/613768_2.11.pdf#page=57) | 处理器辅助供电，按电源和主板手册确认。 |
| [ATX12VO · 主板 10 针](https://cdrdv2-public.intel.com/613768/613768_2.11.pdf#page=55) | 仅 Intel ATX12VO 规范，品牌整机 10 针电源不能直接套用。 |
| [显卡 · PCIe 6 针](https://cdrdv2-public.intel.com/613768/613768_2.11.pdf#page=58) | 显卡设备侧辅助电源。Sense 是检测信号。 |
| [显卡 · PCIe 8 针](https://cdrdv2-public.intel.com/613768/613768_2.11.pdf#page=59) | 显卡设备侧 6+2 接口，不能使用 CPU 4+4 线。 |
| [显卡 · 12V-2x6 16 针](https://cdrdv2-public.intel.com/613768/613768_2.11.pdf#page=67) | 最后四个小触点为 S1–S4。仅用厂商认可的完整线束，勿改接检测脚。 |
| [SATA · 数据 7 针](https://www.seagate.com/content/dam/seagate/assets/support/internal-hard-drive/ssd/barracuda-sata-ssd/_shared/file/204960300_A_BarraCuda-SATA-SSD-manual.pdf) | 按 S1–S7 对照差分信号，注意 L 形防呆口。 |
| [SATA · 硬盘供电 15 针](https://www.seagate.com/content/dam/seagate/assets/support/internal-hard-drive/ssd/barracuda-sata-ssd/_shared/file/204960300_A_BarraCuda-SATA-SSD-manual.pdf) | 按 P1–P15。此处以 BarraCuda SATA SSD 为例，12V 位在该款 SSD 未使用。其他设备的 P3、P11 可能另有定义。 |
| [PS/2 · 键盘 6 针](https://pinoutguide.com/InputCables/KeyboardPC6_pinout.shtml) | 圆形 mini-DIN 按脚号查阅，实际位置不是顺时针排列。 |
| [HDMI · Type A 19 针](https://pinoutguide.com/Video/HDMI_pinout.shtml) | 标准 A 型的传统 TMDS 信号命名，不适用于 Mini 或 Micro。 |
| [RJ45 · T568A](https://www.flukenetworks.com/knowledge-base/application-or-standards-articles-copper/differences-between-wiring-codes-t568a-vs) | 触点朝上，线缆进线口朝自己，从左到右。 |
| [RJ45 · T568B](https://www.flukenetworks.com/knowledge-base/application-or-standards-articles-copper/differences-between-wiring-codes-t568a-vs) | 触点朝上，线缆进线口朝自己，从左到右。 |

## 主板 5V ARGB 和 12V RGB 能混用吗？

不能。供电电压、针位和信号方式不同，不要强插，也不要用被动转接线直接互接。

---

接下来可以试试　[主板风扇接口负载计算](tool-fan-load.md) · [电脑装机预算分配表](tool-pc-budget.md) · [电脑电源功率估算](tool-pc-power.md)

[DIY 入门指南](TOOLS.md#pc-build) · [全部工具](TOOLS.md) · [产品问答](README.md)
