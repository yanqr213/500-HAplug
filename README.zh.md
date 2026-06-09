# SunEnergyXT 500 HA Plug Test

[![GitHub Release][releases-shield]][releases]
[![GitHub Activity][commits-shield]][commits]
[![License][license-shield]](LICENSE)

## Language / Sprache / 语言

- [Deutsch](README.md) (default)
- [中文](README.zh.md)
- [English](README.en.md)

## 介绍

SunEnergyXT 500 HA Plug Test 是一个 Home Assistant 的自定义集成，用于监控和控制 SunEnergyXT 500 系列逆变器。

## 功能

- 监控逆变器的实时状态和数据
- 控制逆变器的各种模式和设置
- 调整逆变器的参数
- 支持通过 Zeroconf 自动发现设备

## 安装

### 通过 HACS 安装（推荐）

1. 在 Home Assistant 中打开 HACS
2. 点击右上角的三个点，选择 "Custom repositories"
3. 输入仓库地址：https://github.com/yanqr213/500-HAplug
4. 选择 "Integration" 作为类别
5. 点击 "Add"
6. 搜索 "SunEnergyXT 500 HA Plug Test"
7. 点击 "下载"（Download）
8. 重启 Home Assistant

### 手动安装

1. 下载最新版本的 [发布包](https://github.com/yanqr213/500-HAplug/releases)
2. 解压到 `config/custom_components/` 目录下
3. 确保目录结构为 `config/custom_components/sunenergyxt_test/`
4. 重启 Home Assistant

#### 最终目录结构示例

```
custom_components
    ├── sunenergyxt_test
        ├── __init__.py
        ├── button.py
        ├── config_flow.py
        ├── const.py
        ├── coordinator.py
        ├── manifest.json
        ├── number.py
        ├── sensor.py
        ├── switch.py
        ├── text.py
        └── translations
            ├── de.json
            ├── en.json
            └── zh-Hans.json
```

## 配置

1. 在 Home Assistant 中，进入 "配置"（Configuration）> "设备与服务"（Devices & Services）
2. 点击 "+ 添加集成"（+ Add Integration）
3. 搜索 "SunEnergyXT 500 HA Plug Test"
4. 按照提示完成配置流程
   - 输入逆变器的 IP 地址
   - 输入逆变器的序列号

## 实体说明

### 传感器（Sensor）

| 实体 ID | 名称 | 单位 | 描述 |
|--------|------|------|------|
| WS | WiFi | - | Wi-Fi网络名称 |
| WR | 网络信号强度 | dB | Wi-Fi信号强度 |
| ST | 系统运行状态 | - | 系统状态 |
| IW | 系统总输入功率 | W | 总输入功率 |
| OP | 系统总输出功率 | W | 总输出功率 |
| PV | PV总输入功率 | W | 光伏总输入功率 |
| PV1 | PV1输入功率 | W | 光伏组串1功率 |
| PV2 | PV2输入功率 | W | 光伏组串2功率 |
| PV3 | PV3输入功率 | W | 光伏组串3功率 |
| PV4 | PV4输入功率 | W | 光伏组串4功率 |
| II1 | PV1输入电流 | A | 光伏组串1输入电流 |
| II2 | PV2输入电流 | A | 光伏组串2输入电流 |
| II3 | PV3输入电流 | A | 光伏组串3输入电流 |
| II4 | PV4输入电流 | A | 光伏组串4输入电流 |
| VP1 | PV1输入电压 | V | 光伏组串1输入电压 |
| VP2 | PV2输入电压 | V | 光伏组串2输入电压 |
| VP3 | PV3输入电压 | V | 光伏组串3输入电压 |
| VP4 | PV4输入电压 | V | 光伏组串4输入电压 |
| GP | 系统并网口功率 | W | 并网口功率 |
| LP | 系统负载口功率 | W | 负载口功率 |
| GD1 | 系统今日市电充电量 | kwh | 今日市电充电量 |
| GD2 | 系统今日市电并网输出电量 | kwh | 今日市电并网输出电量 |
| LD | 系统今日逆变离网输出电量 | kwh | 今日离网输出电量 |
| SC | 系统总电量 | % | 系统电池电量 |
| SC0 | 主机电量 | % | 主机电池电量 |
| SC1 | 从机1电量 | % | 扩展单元1电池电量 |
| SC2 | 从机2电量 | % | 扩展单元2电池电量 |
| SC3 | 从机3电量 | % | 扩展单元3电池电量 |
| SC4 | 从机4电量 | % | 扩展单元4电池电量 |
| SC5 | 从机5电量 | % | 扩展单元5电池电量 |
| ON | 系统电池包在线数量 | - | 在线电池包数量 |
| ES | 系统固件版本号（WiFi） | - | 固件版本号（WiFi单元） |
| BS0 | 系统固件版本号（BMS0） | - | 固件版本号（BMS0） |
| BS1 | 系统固件版本号（BMS1） | - | 固件版本号（BMS1） |
| BS2 | 系统固件版本号（BMS2） | - | 固件版本号（BMS2） |
| BS3 | 系统固件版本号（BMS3） | - | 固件版本号（BMS3） |
| BS4 | 系统固件版本号（BMS4） | - | 固件版本号（BMS4） |
| BS5 | 系统固件版本号（BMS5） | - | 固件版本号（BMS5） |
| AS | 系统固件版本号（交流单元） | - | 固件版本号（交流单元） |
| DS | 系统固件版本号（直流单元） | - | 固件版本号（直流单元） |
| SN | 系统主机SN号 | - | 系统主机序列号 |
| MS | 本地零馈电模式电表状态 | - | 电表状态 |

### 数字（Number）

| 实体 ID | 名称 | 单位 | 范围 | 步长 | 描述 |
|--------|------|------|------|------|------|
| GS | 系统市电口功率设定值 | W | -2400 至 2400 | 10 | 系统市电口功率设定值 |
| IS | 系统最大逆变功率设定值 | W | 1 至 2400 | 10 | 系统最大逆变功率设定值 |
| SI | 系统允许放电最低SOC | % | 1 至 30 | 1 | 系统最低放电SOC |
| SA | 系统允许充电最高SOC | % | 70 至 100 | 1 | 系统最高充电SOC |
| SO | 系统负载口放电SOC下限 | % | 1 至 30 | 1 | 系统负载口放电SOC下限 |
| PT | 系统自动关机时间设置 | min | 30 至 1440 | 1 | 系统自动关机时间 |
| MG | 最大并网输出功率 | W | 1 至 2400 | 1 | 最大并网输出功率 |

### 按钮（Button）

| 实体 ID | 名称 | 描述 |
|--------|------|------|
| RT | 系统重启 | 重启系统 |

### 开关（Switch）

| 实体 ID | 名称 | 描述 |
|--------|------|------|
| LM | 本地模式 | 本地模式开关 |
| MM | 本地零馈电模式 | 本地零馈电模式开关 |
| PM | 并机模式 | 并机模式开关 |
| LFB | 负载优先开关 | 负载优先开关 |
| LPS | 离网口开关 | 离网口开关 |

### 文本（Text）

| 实体 ID | 名称 | 描述 |
|--------|------|------|
| MD | 本地电表数据格式 | 本地电表数据格式 |
| TZ | 系统时区 | 系统时区 |

## 故障排除

### 无法发现设备

- 确保逆变器已开机并连接到网络
- 确保 Home Assistant 与逆变器在同一网络段
- 尝试手动输入逆变器的 IP 地址

### 数据更新不及时

- 检查网络连接是否稳定
- 检查逆变器是否正常工作
- 尝试重启逆变器和 Home Assistant

## 贡献

欢迎贡献代码或提出建议！请在 [GitHub](https://github.com/yanqr213/500-HAplug) 上提交 issue 或 pull request。

## 许可证

此项目采用 MIT 许可证 - 有关详细信息，请参阅 [LICENSE](LICENSE) 文件。

[releases-shield]: https://img.shields.io/github/release/yanqr213/500-HAplug.svg
[releases]: https://github.com/yanqr213/500-HAplug/releases
[commits-shield]: https://img.shields.io/github/commit-activity/y/yanqr213/500-HAplug.svg
[commits]: https://github.com/yanqr213/500-HAplug/commits/main
[license-shield]: https://img.shields.io/github/license/yanqr213/500-HAplug.svg