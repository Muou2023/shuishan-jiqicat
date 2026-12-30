# 极其猫输入法皮肤

极其猫条 · 星眠系列，适用于 Windows。横排时，猫头在左，尾巴在右，候选词排在猫肚皮上。

## 下载

按输入法选一行。压缩包内附安装说明，微软拼音版需要运行独立的托盘程序。

| 输入法 | 版本 | 下载压缩包 | 直接下载皮肤 | 使用说明 |
| --- | --- | --- | --- | --- |
| 搜狗拼音 | 1.2 | [搜狗版 ZIP](https://github.com/yyyyolo7a79-sketch/jiqi-cat-IE-skin/releases/download/v1.2/jiqi-cat-sogou-1.2.zip) | [搜狗 .ssf](https://raw.githubusercontent.com/yyyyolo7a79-sketch/jiqi-cat-IE-skin/main/sogou/极其猫条·星眠轻摇%201.2.ssf) | [搜狗教程](sogou/使用教程.txt) |
| QQ 拼音 | 1.9.1 | [QQ 版 ZIP](https://github.com/yyyyolo7a79-sketch/jiqi-cat-IE-skin/releases/download/qq-v1.9.1/jiqi-cat-qq-1.9.1.zip) | [QQ .qpys](https://raw.githubusercontent.com/yyyyolo7a79-sketch/jiqi-cat-IE-skin/main/qq/极其猫条·星眠%201.9.1.qpys) | [QQ 教程](qq/使用教程.txt) |
| 水杉输入法 | v1.3.0 / v1.2.0 | [0.9.0 双款 ZIP](https://github.com/yyyyolo7a79-sketch/jiqi-cat-IE-skin/releases/download/msime-v1.3.0/jiqi-cat-msime-1.3.0-windows.zip) / [旧版合一 ZIP](https://github.com/yyyyolo7a79-sketch/jiqi-cat-IE-skin/releases/download/msime-v1.3.0/jiqi-cat-msime-1.2.0-windows-legacy.zip) | [皮肤目录](msime/skins) | [水杉说明与教程](msime/README.md) |
| 微软拼音 | 0.9 | [微软拼音 ZIP](https://github.com/yyyyolo7a79-sketch/jiqi-cat-IE-skin/releases/download/microsoft-pinyin-v0.9/jiqi-cat-microsoft-pinyin-0.9.zip) | [纯色肚皮背景](microsoft-pinyin/星眠肚皮.jpg) | [微软拼音教程](microsoft-pinyin/使用教程.txt) |
| 微信输入法 | 计划中 | 暂未发布 | — | — |

搜狗拼音和 QQ 拼音下载 ZIP 后先解压，双击对应的皮肤文件按提示启用；水杉输入法需解压后将皮肤文件夹复制到水杉外部皮肤目录，详见[水杉安装说明](msime/README.md)。打开记事本，切换到中文输入，键入 `jiqi`，先别按空格，就能看到候选框。

## 目录结构

仓库按输入法分目录整理：

- [`sogou/`](sogou/)：Windows 搜狗拼音皮肤（`.ssf`）、使用教程与预览图
- [`qq/`](qq/)：Windows QQ 拼音皮肤（`.qpys`）、使用教程与预览图
- [`microsoft-pinyin/`](microsoft-pinyin/) 包含微软拼音版的使用说明、纯色背景和预览图，程序随 ZIP 发布。
- [`msime/`](msime/)：Windows 水杉输入法移植版（0.9.0 双款包、旧版合一包、皮肤源码、说明与预览图）

## 搜狗拼音 · 星眠轻摇

![搜狗横排动画，猫头轻摇、眨眼、动耳，尾巴摆动](sogou/preview/preview.gif)

横排显示完整猫条，竖排只在候选框左侧保留猫头。右键搜狗状态栏，进入「设置属性」切换排列方式。

<details>
<summary>查看搜狗状态栏、横排与竖排布局</summary>

![搜狗状态栏、横排与竖排布局](sogou/preview/check.png)

</details>

## QQ 拼音 · 星眠

![QQ 横排预览，猫头固定在左侧，右侧尾巴摆动](qq/preview/qq.gif)

右键 QQ 拼音状态栏，打开「属性设置」→「外观」，选择「横排」，取消勾选「单行模式」，点击「应用」。**可以保留「多行候选」**。

1.9.1 将猫头固定在左侧底图，避免展开多行时与尾巴重叠。猫头不眨眼、不摇动，右侧尾巴和星光保留动画。勾选「单行模式」可切回静态布局。

## 微软拼音 · 星眠

![微软拼音横排候选栏，左侧猫头眨眼，右侧尾巴轻摆](microsoft-pinyin/preview.gif)

[下载微软拼音 0.9](https://github.com/yyyyolo7a79-sketch/jiqi-cat-IE-skin/releases/download/microsoft-pinyin-v0.9/jiqi-cat-microsoft-pinyin-0.9.zip)，解压后运行 **StarCat09.exe**。它在托盘运行，打字时自动跟随候选栏，无需输入特定词。右键猫头可调整肚皮厚度、暂停、退出，或开启登录时自动启动。

要获得图中的奶白色肚皮，请在「设置 → 个性化 → 文本输入」里把自定义主题背景换成包内的 **星眠肚皮.jpg**。程序只绘制外围装饰，文字和点击区域由系统控制。

已在 Windows 11 25H2 横排候选栏上试用。系统版本、缩放和贴边位置可能影响跟随效果。程序未签名，校验值见发布页。[安装和卸载说明](microsoft-pinyin/使用教程.txt)

## 水杉输入法 · 星眠轻摇

由 [@Muou2023](https://github.com/Muou2023) 基于搜狗版 v1.2 移植，提供适用于 Windows 水杉 0.9.0 的双款皮肤（`v1.3.0`，含「猫条」与「探头」）以及适用于旧版客户端的横竖排合一皮肤（`v1.2.0`）。

| 猫条 · 推荐横排 | 探头 · 推荐竖排 |
| :---: | :---: |
| <img src="msime/skins/jiqi-cat/preview.png" alt="水杉横排候选框，猫头在左、尾巴在右" width="391"> | <img src="msime/skins/jiqi-cat-peek/preview.png" alt="水杉竖排候选框，猫头从左上角探出" width="249"> |

两个安装包均包含 `jiqi-cat` 目录，请按水杉客户端版本二选一、勿混装。详细版本选择、安装步骤与常见问题请查看 [水杉输入法说明](msime/README.md) 与 [旧版客户端说明](msime/legacy/README.md)。

---

以上为皮肤素材合成或模拟预览。QQ 版动画素材为 25 FPS，客户端实际播放可能更慢；字号和窗口大小会随输入法设置、客户端渲染及系统缩放变化。

## Contributors

感谢所有为本项目提供制作、移植与支持的贡献者：

- [@yyyyolo7a79-sketch](https://github.com/yyyyolo7a79-sketch) — 原作与维护（Windows 搜狗拼音、QQ 拼音皮肤及微软拼音动态装饰）
- [@Muou2023](https://github.com/Muou2023) — Windows 水杉输入法移植版（0.9.0 双款皮肤与旧版横竖排合一皮肤，[#1](https://github.com/yyyyolo7a79-sketch/jiqi-cat-IE-skin/pull/1)）
