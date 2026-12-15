# UGreen Control 4.0.0

绿联 NAS 灯光、硬件监控与 BIOS 管理工具，适用于飞牛 fnOS x86 设备。

[下载安装包](https://github.com/BearHero520/UGreen-Control/releases/tag/v4.0.0) · [项目源码](https://github.com/BearHero520/UGreen-Control) · [问题反馈](https://github.com/BearHero520/UGreen-Control/issues)

## 当前版本

4.0.0 全新 Element Plus 主题蓝交互式界面重构：新增绿联 NAS 实体机前面板数字孪生（实时映射 2/4/6/8 盘位与 DXP480T 灯效、三档活动闪烁、点击高亮定位与 M.2 NVMe 展示）、实时涡轮风扇可视化与快捷调速弹窗、自定义动画下拉选择器与明暗双主题同步（含 ECharts 温控曲线）；新增灯光夜间低亮模式（支持立即低亮与跨午夜定时时段）；按页面与机型硬件能力精准收敛灯光模式切换及纯固态机型温控曲线；全面适配 PC、平板与移动端；优化 CPU 温度采集优先级（优先读取 `coretemp`/`k10temp`/`zenpower` 封装温度，消除与飞牛系统温差）。同时包含 3.3.3/3.3.4 的温控降速与守护对账、NVMe SMART 复合温度采样及 LED MCU 回读修复。

应用支持灯光模式、硬盘活动灯、网络灯、机型与盘位识别，以及在兼容机型上的风扇调速、温控、来电启动、WOL 和 RTC 定时开关机。不同机型的功能以应用内检测结果为准。

## 更新历史

| 版本 | 日期 | 主要更新 |
| --- | --- | --- |
| [4.0.0](https://github.com/BearHero520/UGreen-Control/releases/tag/v4.0.0) | 2026-12-15 | 重构 Element Plus 主题蓝交互式界面，新增 NAS 前面板数字孪生、实时风扇可视化、夜间低亮与明暗双主题；包含 3.3.3/3.3.4 温控、NVMe 温度与 LED 回读修复。 |
| [3.3.2](https://github.com/BearHero520/UGreen-Control/releases/tag/v3.3.2) | 2026-11-30 | 修复智能模式白灯常亮与状态停止更新、NVMe 未映射及概览/设备列表乱序，新增 DXP480T / DXP480T Plus N76 电源灯直控。 |
| [3.2.9](https://github.com/BearHero520/UGreen-Control/releases/tag/v3.2.9) | 2026-11-26 | 修复 DXP8800 系列、DXP2800 EM26 与 iDX6011/6012 OEM V3.0 盘位映射，增强 LED MCU I2C 韧性与多总线探测。 |
| [3.2.0](https://github.com/BearHero520/UGreen-Control/releases/tag/v3.2.0) | 2026-11-16 | 增加 iDX6012 灯光、风扇与电源管理，接入 DXP4800 GT 八点温控。 |
| [3.0.9](https://github.com/BearHero520/UGreen-Control/releases/tag/v3.0.9) | 2026-11-05 | 增加 DXP8800 Pro 风扇调速、转速读取、来电恢复和软件温控曲线。 |
| [3.0.7](https://github.com/BearHero520/UGreen-Control/releases/tag/v3.0.7) | 2026-10-28 | 改进关于页面和项目说明展示。 |
| [3.0.6](https://github.com/BearHero520/UGreen-Control/releases/tag/v3.0.6) | 2026-10-28 | 统一使用 UGREEN-NAS-Hardware v0.3.0。 |
| [3.0.5](https://github.com/BearHero520/UGreen-Control/releases/tag/v3.0.5) | 2026-10-28 | 完成项目仓库迁移并接入新的硬件后端。 |
| [2.2.3](https://github.com/BearHero520/UGreen-Control/releases/tag/v2.2.3) | 2026-10-09 | 缓解 DX4600 的总线忙问题，合并灯状态读取并改进失败重试。 |
| [2.2.0](https://github.com/BearHero520/UGreen-Control/releases/tag/v2.2.0) | 2026-09-19 | 增加 DXP6800 Plus 风扇与来电启动策略。 |
| [2.1.0](https://github.com/BearHero520/UGreen-Control/releases/tag/v2.1.0) | 2026-08-27 | 更名为 UGREEN 工具箱，增加关于页面和新版图标。 |

完整的版本、安装包大小和 SHA256 已同步到源索引的 `releases` 字段。

## 界面截图

截图来自 2.2.3 的飞牛桌面界面，当前版本的具体硬件能力以应用内检测结果为准。

### 总览

<img src="https://raw.githubusercontent.com/BearHero520/FnDepot/main/assets/screenshots/ugreen-control/2.2.3/01-overview.jpg" width="720" alt="UGREEN 工具箱总览页面">

### 灯光设置

<img src="https://raw.githubusercontent.com/BearHero520/FnDepot/main/assets/screenshots/ugreen-control/2.2.3/03-lighting.jpg" width="720" alt="UGREEN 工具箱灯光设置页面">

### 盘位映射

<img src="https://raw.githubusercontent.com/BearHero520/FnDepot/main/assets/screenshots/ugreen-control/2.2.3/04-mapping.jpg" width="720" alt="UGREEN 工具箱盘位映射页面">

### BIOS 与风扇

<img src="https://raw.githubusercontent.com/BearHero520/FnDepot/main/assets/screenshots/ugreen-control/2.2.3/05-bios.jpg" width="720" alt="UGREEN 工具箱 BIOS 控制页面">

<img src="https://raw.githubusercontent.com/BearHero520/FnDepot/main/assets/screenshots/ugreen-control/2.2.3/06-fan.jpg" width="720" alt="UGREEN 工具箱风扇控制页面">

### 电源管理

<img src="https://raw.githubusercontent.com/BearHero520/FnDepot/main/assets/screenshots/ugreen-control/2.2.3/07-power.jpg" width="720" alt="UGREEN 工具箱电源管理页面">

## 安装要求

- fnOS 0.9.27 或更高版本
- x86 平台
- 安装和硬件控制需要 root 权限

请勿与其他 LED 控制程序同时运行。实验性和待验证机型建议先使用应用内的兼容性检测。

## 许可

项目自有代码采用 [GNU Affero General Public License v3.0 only](https://github.com/BearHero520/UGreen-Control/blob/v4.0.0/LICENSE) 授权。
