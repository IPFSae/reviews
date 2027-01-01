# 乐选派在线工具使用指南｜电脑 DIY、网络工程与数码设备检测

怎样对着水晶头排好八根线？换显卡会不会撞冷排？两套内存的 CL 不同，实际延迟差几纳秒？这里按使用场景整理了 **96 篇指南**，每篇都给出一个可以亲手复核的例子。也可以直接进入[乐选派在线工具箱](https://tools.joyingbox.com/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides)按名称搜索。

[回到产品评测目录](README.md)

## 从一件具体的事开始

- **按需求配一台电脑**　[电脑装机预算分配表](tool-pc-budget.md) → [电脑电源功率估算](tool-pc-power.md) → [机箱显卡限长计算器](tool-gpu-fit.md) → [风冷散热器与内存避让计算](tool-cooler-fit.md) → [电脑主板接口与针脚定义图鉴](tool-pinout.md)
- **旧电脑升级 SSD 与内存**　[M.2 固态硬盘尺寸对照](tool-m2-fit.md) → [PCIe 通道带宽对比](tool-pcie.md) → [SSD 容量与分区余量计算](tool-ssd-space.md) → [DDR 内存时序延迟换算](tool-ram-latency.md) → [内存理论带宽计算](tool-ram-bandwidth.md)
- **自制跳线，规划办公室网络**　[RJ45 网线水晶头接线图](tool-rj45.md) → [PoE 交换机供电预算计算](tool-poe.md) → [IPv4 子网掩码计算器](tool-subnet.md) → [VLSM 子网划分规划器](tool-vlsm.md) → [办公室网络带宽估算](tool-uplink.md)
- **检查新到的显示器**　[屏幕坏点检测](tool-screen.md) → [灰阶与色彩渐变测试](tool-gradient.md) → [显示器色域与色彩空间测试](tool-gamut.md) → [刷新率与帧时间测试](tool-refresh.md)
- **定位游戏鼠标卡顿**　[鼠标按键与双击测试](tool-mouse.md) → [鼠标移动轨迹测试](tool-track.md) → [鼠标回报率在线测试](tool-poll.md) → [鼠标点击延迟测试](tool-latency.md)
- **从选鞋到估算海淘成本**　[脚宽与鞋楦对照](tool-foot.md) → [鞋码换算与选码](tool-shoe.md) → [耐克鞋码对照换算](tool-nike.md) → [国际快递体积重计算器](tool-volume.md) → [首重续重运费计算](tool-freight.md) → [海外购物到手价](tool-landed.md)
- **把手机照片整理成附件**　[图片隐私遮挡](tool-redact.md) → [图片裁剪与改尺寸](tool-crop.md) → [图片压缩与格式转换](tool-compress.md) → [图片转 PDF](tool-imgpdf.md) → [PDF 合并与提取](tool-pdf.md)

## 按分类查找

[屏幕色彩](#display) · [鼠标键盘](#input) · [鞋码身高](#shoes) · [跨境物流](#shipping) · [图片处理](#images) · [影音检测](#av) · [数码计算](#digital) · [办公文件](#office) · [文本数据](#text) · [网络工程](#network) · [DIY 入门](#pc-build) · [DIY 进阶](#pc-upgrade) · [DIY 高级](#pc-pro)

<a id="display"></a>

## 屏幕色彩（9）

新买的屏幕有亮点吗？从纯色检查、灰阶和广色域对照开始，再按桌深和缩放比例比较显示器、电视与投影画面。

| 使用指南 | 在线工具 |
| --- | --- |
| [黑底有亮斑，怎么拍照给售后看？](tool-screen.md) | [屏幕坏点检测](https://tools.joyingbox.com/screen/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [同样是 27 英寸，2K 和 4K 字有多大差别？](tool-ppi.md) | [屏幕尺寸与 PPI 对比](https://tools.joyingbox.com/ppi/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [为什么 240 Hz 屏幕偶尔感觉像掉帧？](tool-refresh.md) | [刷新率与帧时间测试](https://tools.joyingbox.com/refresh/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [房间只有 2.8 米，能投 100 英寸吗？](tool-projector.md) | [投影距离计算器](https://tools.joyingbox.com/projector/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [笔记本外接 4K 屏，能同时摆几列文档？](tool-scale.md) | [显示器缩放计算器](https://tools.joyingbox.com/scale/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [沙发背墙距电视墙 3.5 米，买多大电视？](tool-viewing.md) | [电视观看距离计算器](https://tools.joyingbox.com/viewing/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [修图屏切换 sRGB 后颜色变了，怎么对照？](tool-gamut.md) | [显示器色域与色彩空间测试](https://tools.joyingbox.com/gamut/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [新显示器看天空有一圈圈条纹，问题在哪？](tool-gradient.md) | [灰阶与色彩渐变测试](https://tools.joyingbox.com/gradient/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [白底灰字多深才能满足正文对比度？](tool-contrast.md) | [文字颜色对比度检查](https://tools.joyingbox.com/contrast/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |

<a id="input"></a>

## 鼠标键盘（10）

检查鼠标跳点、误双击、事件频率和延迟，按键盘组合键或转动手柄摇杆，区分输入设置、浏览器表现与硬件指标。

| 使用指南 | 在线工具 |
| --- | --- |
| [空格键偶尔没反应，怎样复现？](tool-keyboard.md) | [键盘按键测试](https://tools.joyingbox.com/keyboard/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [鼠标单击变双击，怎样留下一份复测记录？](tool-mouse.md) | [鼠标按键与双击测试](https://tools.joyingbox.com/mouse/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [鼠标从 500 Hz 换到 1000 Hz，怎么知道设置生效？](tool-poll.md) | [鼠标回报率在线测试](https://tools.joyingbox.com/poll/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [鼠标点击延迟偶尔飙高，该先看哪项？](tool-latency.md) | [鼠标点击延迟测试](https://tools.joyingbox.com/latency/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [鼠标画圆时突然跳了一段，怎样排查？](tool-track.md) | [鼠标移动轨迹测试](https://tools.joyingbox.com/track/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [鼠标连点 5 秒和 10 秒，成绩怎么比较？](tool-cps.md) | [鼠标连点速度测试](https://tools.joyingbox.com/cps/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [1200 DPI 改成 800 DPI，怎样保持游戏手感？](tool-sensitivity.md) | [鼠标 DPI 灵敏度换算](https://tools.joyingbox.com/sensitivity/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [手机打字时屏幕边缘老漏触，怎么复测？](tool-touch.md) | [手机多点触控测试](https://tools.joyingbox.com/touch/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [手柄摇杆松手后人物还在走，怎样检查漂移？](tool-gamepad.md) | [游戏手柄按键与摇杆测试](https://tools.joyingbox.com/gamepad/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [反应时间五轮里有一次特别慢，怎么看成绩？](tool-reaction.md) | [视觉反应时间测试](https://tools.joyingbox.com/reaction/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |

<a id="shoes"></a>

## 鞋码身高（6）

海淘鞋履前先量双脚，按品牌核对英美欧码、楦宽和跟高。跨境选购还可换算身高体重与跑步配速。

| 使用指南 | 在线工具 |
| --- | --- |
| [按脚长选运动鞋时，哪个尺码更值得先试？](tool-shoe.md) | [鞋码换算与选码](https://tools.joyingbox.com/shoe/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [只有一张耐克鞋盒照片，怎样核对海淘尺码？](tool-nike.md) | [耐克鞋码对照换算](https://tools.joyingbox.com/nike/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [跑鞋长度刚好，为什么前掌仍然挤？](tool-foot.md) | [脚宽与鞋楦对照](https://tools.joyingbox.com/foot/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [英文身高 5.9 ft 和 5 英尺 9 英寸一样吗？](tool-height.md) | [身高厘米英尺换算](https://tools.joyingbox.com/height/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [海外商品标注 2 lb 8 oz，折合多少公斤？](tool-weight.md) | [体重公斤斤磅换算](https://tools.joyingbox.com/weight/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [10 公里想跑进 55 分钟，每公里要多快？](tool-pace.md) | [跑步配速与完赛时间](https://tools.joyingbox.com/pace/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |

<a id="shipping"></a>

## 跨境物流（12）

从外箱尺寸和毛重算计费重，比较直邮与转运报价，试算合箱、包装、时效和到手成本。报价参数按你的线路填写。

| 使用指南 | 在线工具 |
| --- | --- |
| [鞋盒换成小纸箱，运费能省多少？](tool-volume.md) | [国际快递体积重计算器](https://tools.joyingbox.com/volume/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [首重便宜的线路一定划算吗？](tool-freight.md) | [首重续重运费计算](https://tools.joyingbox.com/freight/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [两种尺寸的纸箱拼在一起怎么算方数？](tool-cbm.md) | [海运立方数与密度](https://tools.joyingbox.com/cbm/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [纸箱只差 2 厘米就超限，缩哪一边有效？](tool-girth.md) | [快递围长与超限检查](https://tools.joyingbox.com/girth/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [外箱装得下 24 件，为什么实际只能放 18 件？](tool-packing.md) | [外箱装箱数量计算](https://tools.joyingbox.com/packing/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [三人拼单如何分摊 63 元运费？](tool-split-fee.md) | [合箱运费分摊](https://tools.joyingbox.com/split-fee/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [两件海外商品的实际单价怎么算？](tool-landed.md) | [海外购物到手价](https://tools.joyingbox.com/landed/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [固定手续费和百分比手续费在哪个金额打平？](tool-fx.md) | [跨境支付汇率对比](https://tools.joyingbox.com/fx/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [两个包裹合箱，仓租最多能接受多少？](tool-consolidate.md) | [合箱与分开发货对比](https://tools.joyingbox.com/consolidate/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [周五交运遇到周一停运，三个工作日到哪天？](tool-eta.md) | [物流工作日推算](https://tools.joyingbox.com/eta/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [海淘运单写 18×12×8 英寸和 5 磅，怎么填国内表格？](tool-carton.md) | [英寸磅包裹尺寸换算](https://tools.joyingbox.com/carton/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [多等三天再发货会增加多少钱仓租？](tool-warehouse.md) | [仓储费计算器](https://tools.joyingbox.com/warehouse/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |

<a id="images"></a>

## 图片处理（9）

给报名照压缩体积，给截图打码，检查照片参数或拼接长图。图片在设备上处理，可下载后再核对尺寸和透明背景。

| 使用指南 | 在线工具 |
| --- | --- |
| [1 MB 的照片怎样压到 300 KB？](tool-compress.md) | [图片压缩与格式转换](https://tools.joyingbox.com/compress/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [横屏视频封面怎么裁成竖版头像？](tool-crop.md) | [图片裁剪与改尺寸](https://tools.joyingbox.com/crop/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [十张订单截图怎么拼接才不漏一行？](tool-join.md) | [图片拼接长图](https://tools.joyingbox.com/join/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [两个页面的品牌蓝是不是同一个颜色？](tool-color.md) | [图片取色器](https://tools.joyingbox.com/color/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [同一张照片从相册和聊天软件导出，参数还在吗？](tool-exif.md) | [照片 EXIF 信息查看](https://tools.joyingbox.com/exif/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [产品细节图加水印，怎么不挡住型号？](tool-watermark.md) | [图片加文字水印](https://tools.joyingbox.com/watermark/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [快递单照片怎么检查有没有漏遮信息？](tool-redact.md) | [图片隐私遮挡](https://tools.joyingbox.com/redact/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [把 3 比 2 的照片放进正方形，究竟会裁掉多少？](tool-aspect.md) | [图片比例与像素换算](https://tools.joyingbox.com/aspect/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [2400×1600 像素的照片适合冲印多大？](tool-print.md) | [照片打印尺寸计算](https://tools.joyingbox.com/print/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |

<a id="av"></a>

## 影音检测（7）

视频会议前检查摄像头、麦克风和声道，剪出需要的录音、截取视频画面、调整字幕或按目标体积估算码率。

| 使用指南 | 在线工具 |
| --- | --- |
| [麦克风录音发闷，怎样比较两个输入设备？](tool-mic.md) | [麦克风录音测试](https://tools.joyingbox.com/mic/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [新耳机听脚步声方向不对，怎么分清左右？](tool-stereo.md) | [耳机左右声道测试](https://tools.joyingbox.com/stereo/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [视频会议前怎么确认镜头角度和画面范围？](tool-webcam.md) | [摄像头在线测试](https://tools.joyingbox.com/webcam/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [运动视频怎么选出人脸最清楚的一帧？](tool-frame.md) | [视频截图提取](https://tools.joyingbox.com/frame/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [录音只想留中间 15 秒，怎么剪得自然？](tool-trim.md) | [音频裁剪转 WAV](https://tools.joyingbox.com/trim/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [字幕第 10 秒就出来，声音第 12 秒才到怎么办？](tool-srt.md) | [SRT 字幕时间轴调整](https://tools.joyingbox.com/srt/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [5 分钟视频要控制在 60 MB，编码器填多少？](tool-bitrate.md) | [视频目标码率计算器](https://tools.joyingbox.com/bitrate/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |

<a id="digital"></a>

## 数码计算（7）

比较电池续航、设备用电和存储容量，算清拍摄时长、下载速度与硬盘阵列可用空间，选配置时留好余量。

| 使用指南 | 在线工具 |
| --- | --- |
| [宽带升级到 500 兆，下载 50 GB 要多久？](tool-download.md) | [下载时间计算器](https://tools.joyingbox.com/download/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [在手机上怎么量耳塞或小配件的尺寸？](tool-ruler.md) | [屏幕在线尺子](https://tools.joyingbox.com/ruler/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [4 台摄像头连续录 7 天需要多大硬盘？](tool-storage.md) | [视频存储空间计算器](https://tools.joyingbox.com/storage/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [10000 毫安充电宝能给手机充两次吗？](tool-power.md) | [充电宝能充几次](https://tools.joyingbox.com/power/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [显示器工作 8 小时，待机 16 小时，一个月几度电？](tool-energy.md) | [设备电费计算器](https://tools.joyingbox.com/energy/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [电池剩 70%，留 10% 不用，还能办公多久？](tool-runtime.md) | [电池续航时间估算](https://tools.joyingbox.com/runtime/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [三块 6 TB 硬盘组 RAID 5，有多少可用空间？](tool-raid.md) | [NAS 硬盘阵列容量计算](https://tools.joyingbox.com/raid/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |

<a id="office"></a>

## 办公文件（6）

合并扫描件、按页整理 PDF，识别截图里的二维码，检查文件完整性或预览表格。所有操作都在浏览器中完成。

| 使用指南 | 在线工具 |
| --- | --- |
| [活动海报的二维码印多大才好扫？](tool-qr.md) | [二维码生成器](https://tools.joyingbox.com/qr/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [如何合并合同正文和签字页，避免顺序错乱？](tool-pdf.md) | [PDF 合并与提取](https://tools.joyingbox.com/pdf/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [横竖照片混排，怎么做成可打印的 PDF？](tool-imgpdf.md) | [图片转 PDF](https://tools.joyingbox.com/imgpdf/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [移动硬盘拷贝完成后怎么验收？](tool-hash.md) | [文件哈希校验](https://tools.joyingbox.com/hash/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [同一台手机里的海报二维码怎样读出来？](tool-scan.md) | [二维码图片识别](https://tools.joyingbox.com/scan/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [带逗号的商品名怎样避免在表格里串列？](tool-csv.md) | [CSV 转 JSON 与表格预览](https://tools.joyingbox.com/csv/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |

<a id="text"></a>

## 文本数据（5）

比较两版稿件，清理重复行、检查 JSON、转换时间戳。适合批量整理产品清单、字幕文稿和设备日志。

| 使用指南 | 在线工具 |
| --- | --- |
| [两版配置文件改了哪几个字段？](tool-diff.md) | [文本差异对比](https://tools.joyingbox.com/diff/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [一份清单里有 A12、a12 和重复空行，应该保留几条？](tool-dedupe.md) | [文本按行去重](https://tools.joyingbox.com/dedupe/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [中文标题混入英文和数字，怎么判断是否超限？](tool-count.md) | [中英文字数统计](https://tools.joyingbox.com/count/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [配置只有一行，怎么快速找到少掉的逗号？](tool-json.md) | [JSON 格式化与校验](https://tools.joyingbox.com/json/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [日志里两条记录差了几秒，怎么排除单位混用？](tool-timestamp.md) | [Unix 时间戳转换](https://tools.joyingbox.com/timestamp/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |

<a id="network"></a>

## 网络工程（10）

从水晶头线序到交换机供电，先规划 IPv4 与 IPv6 地址，再核算链路容量、传输流量和光纤损耗。

| 使用指南 | 在线工具 |
| --- | --- |
| [自己压网线，第一根白橙还是白绿？](tool-rj45.md) | [RJ45 网线水晶头接线图](https://tools.joyingbox.com/rj45/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [192.168.1.78/27 的网段怎么心算？](tool-subnet.md) | [IPv4 子网掩码计算器](https://tools.joyingbox.com/subnet/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [一个 /24 怎么给 70、28 和 12 台终端分网段？](tool-vlsm.md) | [VLSM 子网划分规划器](https://tools.joyingbox.com/vlsm/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [怎样判断两个 IPv6 地址是否在同一 /64？](tool-ipv6.md) | [IPv6 压缩展开与前缀计算](https://tools.joyingbox.com/ipv6/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [100 Mbps 专线往返 80 毫秒，单流需要多少在途数据？](tool-bdp.md) | [带宽时延积 BDP 计算器](https://tools.joyingbox.com/bdp/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [8 个 AP 加 6 台摄像头，240 W 交换机够吗？](tool-poe.md) | [PoE 交换机供电预算计算](https://tools.joyingbox.com/poe/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [增加两对光纤连接器，余量会减少多少？](tool-fiber.md) | [光纤链路损耗预算](https://tools.joyingbox.com/fiber/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [每月 400 GB 配额，日均能用多少？](tool-traffic.md) | [服务器月流量与带宽换算](https://tools.joyingbox.com/traffic/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [30 台同时开视频会议，百兆上行够不够？](tool-uplink.md) | [办公室网络带宽估算](https://tools.joyingbox.com/uplink/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [每月 99.95% 可用性，已经停机 10 分钟还剩多少？](tool-sla.md) | [网络 SLA 可用性计算器](https://tools.joyingbox.com/sla/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |

<a id="pc-build"></a>

## DIY 入门（5）

第一次装电脑，先分配主机预算，对照机箱和硬件尺寸，估算整机供电，再按图核对开机键、风扇与灯效插头。

| 使用指南 | 在线工具 |
| --- | --- |
| [预算 7000 元的主机，显卡最多能花多少？](tool-pc-budget.md) | [电脑装机预算分配表](https://tools.joyingbox.com/pc-budget/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [同一台电脑换显卡，电源余量还够吗？](tool-pc-power.md) | [电脑电源功率估算](https://tools.joyingbox.com/pc-power/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [机箱前面装冷排后，还剩多长显卡空间？](tool-gpu-fit.md) | [机箱显卡限长计算器](https://tools.joyingbox.com/gpu-fit/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [高马甲内存会让风冷散热器顶住侧板吗？](tool-cooler-fit.md) | [风冷散热器与内存避让计算](https://tools.joyingbox.com/cooler-fit/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [机箱前面板线插错了，怎么找到开机、复位和指示灯针脚？](tool-pinout.md) | [电脑主板接口与针脚定义图鉴](https://tools.joyingbox.com/pinout/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |

<a id="pc-upgrade"></a>

## DIY 进阶（6）

升级电脑前核对 M.2 长度、固态硬盘可用空间与写入量，算清风扇和灯效负载，记录升级前后的温度。

| 使用指南 | 在线工具 |
| --- | --- |
| [笔记本能不能把 2242 固态换成 2280？](tool-m2-fit.md) | [M.2 固态硬盘尺寸对照](https://tools.joyingbox.com/m2-fit/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [2 TB 硬盘预留一成空间后能装几个大游戏？](tool-ssd-space.md) | [SSD 容量与分区余量计算](https://tools.joyingbox.com/ssd-space/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [固态硬盘一年写了 36.5 TB，怎样估算年写入强度？](tool-ssd-life.md) | [SSD 写入量与 TBW 估算](https://tools.joyingbox.com/ssd-life/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [四把 0.3 A 风扇能不能接一个 1 A 插座？](tool-fan-load.md) | [主板风扇接口负载计算](https://tools.joyingbox.com/fan-load/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [两条灯带接一个 5V ARGB 接口，功率怎么算？](tool-rgb-load.md) | [ARGB 与 RGB 灯效负载计算](https://tools.joyingbox.com/rgb-load/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [换硅脂后处理器低了 4 度，效果有多大？](tool-thermal.md) | [电脑散热前后温差对比](https://tools.joyingbox.com/thermal/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |

<a id="pc-pro"></a>

## DIY 高级（4）

换算内存时序与带宽、PCIe 通道容量和显示信号数据量，比较不同配置的理论上限与实际差距。

| 使用指南 | 在线工具 |
| --- | --- |
| [DDR4 3600 CL18 和 3200 CL16 的 CAS 时间差多少？](tool-ram-latency.md) | [DDR 内存时序延迟换算](https://tools.joyingbox.com/ram-latency/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [DDR5 5600 双通道，每秒能传多少数据？](tool-ram-bandwidth.md) | [内存理论带宽计算](https://tools.joyingbox.com/ram-bandwidth/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [PCIe 5.0 x4 与 4.0 x8 带宽有什么差别？](tool-pcie.md) | [PCIe 通道带宽对比](https://tools.joyingbox.com/pcie/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
| [把 4K 120Hz 从 8bit 调到 10bit，数据量增加多少？](tool-video-link.md) | [显示信号数据率计算](https://tools.joyingbox.com/video-link/?utm_source=github&utm_medium=referral&utm_campaign=reviews_guides&utm_content=index) |
