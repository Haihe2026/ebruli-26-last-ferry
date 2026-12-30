# 末班渡轮 · Son Vapur

![伊斯坦布尔的茶馆亮起灯，猫在红茶和芝麻面包圈旁打盹，渡轮驶过海峡](preview.gif)

**入夜以后，招牌上的小点还看得清吗？** [12 秒短片](demo.mp4) · [English](README.md) · [土耳其语提示词](prompts.md)

## 给茶馆取一个名字

[下载 ZIP](https://github.com/Haihe2026/ebruli-26-last-ferry/archive/refs/heads/main.zip)，解压后用现代浏览器打开 [index.html](index.html)。单文件离线运行，无需账户或密钥。

1. 点 **Sunset** 回到日落时分。注意 **Kıyı** 中的两个无点小写字母 ı，以及 **Çay Evi** 末尾的有点小写字母 i。
2. 点 **Turkish caps**，两行应分别显示 **KIYI** 和 **ÇAY EVİ**。也可输入 **Işık** 和 **Köşkü**，观察下方的弯钩和上方的变音符号。长文字会自动缩小，短店名更清楚。
3. 点 **Play** 看渡轮经过，招牌边缘的小灯依次进入夜色。拖动时间条或用方向键逐步调整。点 **Night** 直接看夜景，点 **Reset sign** 恢复原来的文字。
4. 点 **Save PNG** 保存当前 1280 × 720 画面。分别保存日落和夜景。随附的[静音短片](demo.mp4)使用原始店名。浏览器字体随设备而异。

## 比较亮灯前后的字形

使用随附的[日落图](before.png)和[夜景图](after.png)，也可以选自己的两张照片。在[双图对比](https://teruns.com/before-after-studio?utm_source=github&utm_medium=last_ferry&utm_campaign=before-after-studio)中选择两张图片，点 **Side by side**，展开 **Adjust individual images**，勾选 **Show whole image**，导出并排 PNG。重点看 Ç 的下钩是否碰到边框，以及转为大写后 İ 的点是否被灯光盖住。

自己拍摄时固定手机，用招牌上的一个字母对齐两张照片。站内工具负责双图比较。渡轮动画、灯光和可编辑文字都在本地文件中。

[更多原创动效与试做入口](https://github.com/Haihe2026/awesome-ai-motion-examples)

## 与 Ebruli 的关系

BilgiCoderTeam 的 [Ebruli 模型卡](https://huggingface.co/bilgicoderteam/Ebruli)介绍了一套基于 Z-Image 的土耳其语文生图早期预览模型。[2.6.0](https://huggingface.co/bilgicoderteam/Ebruli/commit/6fd92f862535bf6d07108861cec081effde1904a)更新了理解土耳其语短指令的语言适配器，绘图权重沿用 2.5 版。建议把短句理解和引号内店名的逐字准确性分开检查。

这是 Teruns 用 Canvas 自绘的虚构海峡茶馆。文字使用本地字体和土耳其语大小写规则绘制，供核对目标字形。未运行 Ebruli，未评测模型准确率。提示词是原创练习稿，未实测模型输出。仓库不含模型文件或服务接入。

本仓库原创代码、文字与画面采用 [MIT 许可](LICENSE)。如需使用模型文件，请另阅 [Ebruli 许可](https://huggingface.co/bilgicoderteam/Ebruli/blob/main/LICENSE.md)。
