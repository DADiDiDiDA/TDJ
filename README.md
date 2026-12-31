# 天地劫：幽城再临 · 日常挂机

[![Release](https://img.shields.io/github/v/release/DADiDiDiDA/TDJ?label=release)](https://github.com/DADiDiDiDA/TDJ/releases/latest)
[![License](https://img.shields.io/github/license/DADiDiDiDA/TDJ?label=license)](LICENSE)
[![MaaFramework](https://img.shields.io/badge/framework-MaaFramework-blueviolet)](https://github.com/MaaXYZ/MaaFramework)
![Platform](https://img.shields.io/badge/platform-Windows%20%2B%20Android-3ddc84)

> 个人自用存档：基于 [MaaFramework](https://github.com/MaaXYZ/MaaFramework) 把《天地劫：幽城再临》的日常任务自动化。
> 任务逻辑都写在 `assets/` 里，欢迎直接 copy 改造，无需询问，也无需另行告知。
> 使用官方 PC 端运行（模拟器未经测试）。

## 它能做什么

基于 `assets/interface.json` 共提供 **13 项任务**，**默认全部勾选**；在 MAA 启动器（MFAAvalonia）的任务列表中勾选 / 取消对应项，即可自定义要运行的任务。

| 任务 | 说明 | 默认勾选 | 相关选项 |
| --- | --- | --- | --- |
| **进入游戏** | 自动登录进入游戏主界面（不启动游戏，请在启动器中启动） | 是 | — |
| **领取邮件** | 领取邮箱内的全部奖励 | 是 | — |
| **赠送友情点** | 向同服好友赠送友情点 | 是 | — |
| **山河志派遣** | 自动进行山河志派遣 | 是 | — |
| **刷灵脉光渊** | 刷取一次灵脉光渊并领取旧世奖励，可在选项中选择属性 | 是 | 灵脉光渊 - 选择属性 |
| **刷蚀之隙** | 刷取一次第一章简单难度的蚀之隙，以完成日常任务 | 是 | — |
| **刷体力** | 按选项扫荡指定关卡，可选关卡、创命之间属性与刷取方式 | 是 | 选择关卡、创命之间属性、刷取方式 |
| **天地阁加速** | 执行天地阁加速 | 是 | — |
| **幻境挑战** | 完成一次幻境挑战 | 是 | — |
| **每日免费召唤** | 进行每日免费召唤一次 | 是 | — |
| **通关文牒奖励** | 领取通关文牒奖励 | 是 | — |
| **周常处理** | 处理旧世周常、三途川扫荡与周常奖励领取 | 是 | — |
| **领取历练奖励** | 领取历练任务的每日奖励 | 是 | — |

## 任务选项

| 适用任务 | 选项 | 可选值 | 默认 |
| --- | --- | --- | --- |
| 刷灵脉光渊 | 灵脉光渊 - 选择属性 | 炎之灵脉 / 冰之灵脉 / 雷之灵脉 / 光之灵脉 / 暗之灵脉 / 幽之灵脉 | 炎之灵脉 |
| 刷体力 | 选择关卡 | 创命之间 / 剑论九州 / 海捕今 / 幻海魂渊 / 魂海渊祭 | 创命之间 |
| 刷体力 | └ 创命之间 - 选择属性（选「创命之间」后出现） | 火属相 / 冰属相 / 雷属相 / 暗属相 | 火属相 |
| 刷体力 | └ 选择刷取方式（选择任意关卡后出现） | 扫荡 / 正常对战 | 扫荡 |

- **灵脉光渊 - 选择属性**：选择「刷灵脉光渊」要刷取的灵脉属性，默认炎之灵脉。
- **选择关卡**：选择「刷体力」要刷取的关卡，默认创命之间。
- **创命之间 - 选择属性**：选择创命之间的属性，默认火属相。
- **选择刷取方式**：选择刷取关卡的方式，默认扫荡。

## 使用前准备

- **控制器**：桌面端（Windows，窗口标题含「天地劫」或「TDJ」，`PrintWindow` 截图）或安卓端（ADB）；请使用**官方 PC 端**运行（模拟器未经测试）
- 分辨率建议 **1920 × 1080**
- 「进入游戏」不会启动游戏；启动游戏请在启动器设置中执行
- 赠送友情点仅针对同服好友；「刷蚀之隙」固定为第一章简单难度

## 安装与运行

### 下载发布包（推荐）

1. 前往 [Releases](https://github.com/DADiDiDiDA/TDJ/releases/latest)，按操作系统与架构下载对应压缩包：
    - Windows 通常选择 `TDJ-win-x86_64-v*.zip`（ARM 设备选 `aarch64`）
    - macOS / Linux 同理，按 `<os>-<arch>` 选择
2. 解压后运行目录中的 MFAAvalonia 启动器（Windows 为 `MFAAvalonia.exe`）。
    - 启动器为非自包含发布，若提示缺少运行时，请先安装 [.NET 10 Runtime](https://dotnet.microsoft.com/download/dotnet/10.0)
3. 按「使用前准备」完成窗口与游戏设置，在启动器中勾选任务后开始运行

### 从源码运行与打包

本仓库基于 [MaaPracticeBoilerplate](https://github.com/MaaXYZ/MaaPracticeBoilerplate) 模板：本地调试与构建流程见 [开发文档](docs/zh_cn/develop/how_to_develop.md)；推送 `v*` 标签后由 [install 工作流](.github/workflows/install.yml) 自动打包并发布 Release。

## 项目结构

```text
assets/
├── interface.json      # 任务、选项与控制器定义（Project Interface V2）
└── resource/
    ├── pipeline/       # 任务流水线
    ├── image/          # 图像模板
    └── model/          # OCR 等模型
agent/                  # Python 自定义动作 / 识别器
docs/zh_cn/develop/     # 开发与打包说明
```

## 说明

- 自用稳定，日常够用；遇到问题会更新修复。
- 长期不更新，即视为弃坑。
- 本项目以 [MIT License](LICENSE) 开源，仅供学习与个人使用；请遵守游戏用户协议，使用脚本产生的账号风险由使用者自行承担。
