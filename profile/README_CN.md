<a href="https://github.com/Wireless-TAG-Maker/WT_BSP/blob/main/README_CN.md#支持的开发板"><img src="https://raw.githubusercontent.com/Wireless-TAG-Maker/.github/main/profile/assets/wireless-tag.svg" width="100%" alt="启明云端 Wireless-Tag ESP32 开发板实物图，从左至右为 WT9932C3-TINY、WT9932S31-TINY、WT9932P4C61-TINY"></a>

<p align="center">
  <a href="https://wiki.wireless-tag.com/docs/zh/index.html">硬件文档</a> &nbsp;·&nbsp;
  <a href="https://wiki.wireless-tag.com/tools/?tool=flash">在线烧录</a> &nbsp;·&nbsp;
  <a href="https://github.com/Wireless-TAG-Maker/WT_BSP/blob/main/README_CN.md#示例索引">示例索引</a> &nbsp;·&nbsp;
  <a href="https://github.com/Wireless-TAG-Maker" lang="en">English</a>
</p>

## TINY 开发板快速上手

**ESP-IDF** · [WT_BSP](https://github.com/Wireless-TAG-Maker/WT_BSP/blob/main/README_CN.md#快速上手) 支持 [8 款 TINY 开发板](https://github.com/Wireless-TAG-Maker/WT_BSP/blob/main/README_CN.md#支持的开发板)。先烧录 [Hello World](https://github.com/Wireless-TAG-Maker/WT_BSP/tree/main/examples/get-started/hello_world)，在串口监视器里确认板卡型号和 PCB 版本。

**Arduino** · [配置 Arduino IDE](https://wiki.wireless-tag.com/docs/zh/development-environment/arduino-ide.html) 并安装 [WirelessTagTiny](https://github.com/Wireless-TAG-Maker/WirelessTagTiny) 库。运行 [RGBButton](https://github.com/Wireless-TAG-Maker/WirelessTagTiny/tree/main/examples/RGBButton) 示例，按住 BOOT 键，板载 RGB 灯就会从绿色变成红色。

## 应用项目

| 项目 | 适用板型与功能 |
| :--- | :--- |
| [触屏相机](https://github.com/Wireless-TAG-Maker/WT_Camera_Demo) | **P4 系列** · 接入 SC2336 摄像头，在触摸屏上实时取景、拍照和录像。 |
| [USB 摄像头](https://github.com/Wireless-TAG-Maker/WT_BSP/tree/main/examples/media/dvp_to_uvc) | **S31-TINY** · 通过 USB 把 GC2145 采集的画面传到电脑，作为 UVC 摄像头使用。 |
| [USB 副屏](https://github.com/Wireless-TAG-Maker/WT_USB_Display) | **P4C61-TINY** · 将 macOS 或 Windows 桌面扩展到 10.1 英寸 MIPI 屏。 |
| [网络收音机](https://github.com/Wireless-TAG-Maker/wt9932s3-nano-web-radio) | **S3-NANO** · 用旋钮选台，在 OLED 上查看电台名称，通过 PCM5102 输出音频。 |

### 按板型查找入门指南

[C2](https://wiki.wireless-tag.com/docs/zh/WT9932C2-TINY/getting_started.html) · [C3](https://wiki.wireless-tag.com/docs/zh/WT9932C3-TINY/getting_started.html) · [C5](https://wiki.wireless-tag.com/docs/zh/WT9932C5-TINY/getting_started.html) · [C61](https://wiki.wireless-tag.com/docs/zh/WT9932C61-TINY/getting_started.html) · [S31](https://wiki.wireless-tag.com/docs/zh/WT9932S31-TINY/getting_started.html) · [P4](https://wiki.wireless-tag.com/docs/zh/WT9932P4-TINY/getting_started.html) · [P4X](https://wiki.wireless-tag.com/docs/zh/WT9932P4-TINY/board_features.html) · [P4C61](https://wiki.wireless-tag.com/docs/zh/WT9932P4C61-TINY/getting_started.html)

遇到问题时，请在对应项目的 Issues 中附上板卡型号、软件版本和复现步骤。
