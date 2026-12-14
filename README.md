# Turnip Gale 722 · 疾风 v1.0

**Adreno 722 · Android ARM64 · API 29+ · KGSL**

基于 Mesa Turnip 27.0.0-devel 和 ARMSX2 axfl3-007 的非官方 Vulkan 驱动，供支持自定义驱动的 Android 应用使用。

[下载三版合集](https://github.com/BaruaBee/Turnip-Gale-722/releases/download/v1.0/Turnip-Gale-722-v1.0-Collection.zip) · [SHA-256 校验值](https://github.com/BaruaBee/Turnip-Gale-722/releases/download/v1.0/SHA256SUMS.txt)

| 单版下载 | 使用建议 | 启动日志标识 |
| --- | --- | --- |
| [Turnip Gale 722](https://github.com/BaruaBee/Turnip-Gale-722/releases/download/v1.0/Turnip-Gale-722-v1.0.zip) | 优先保留画面细节，沿用应用指定的着色率。 | `git-ax007-g20` |
| [Turnip Gale 722 Pro](https://github.com/BaruaBee/Turnip-Gale-722/releases/download/v1.0/Turnip-Gale-722-v1.0-Pro.zip) | 日常游戏推荐。部分绘制使用 2×1 可变着色率，局部细节可能减少。 | `git-ax007-g20x` |
| [Turnip Gale 722 ProMax](https://github.com/BaruaBee/Turnip-Gale-722/releases/download/v1.0/Turnip-Gale-722-v1.0-ProMax.zip) | 实验版。沿用 Pro 的着色策略，优先使用 SYSMEM，优化小批量提交，向内核请求图形队列最高性能档。可能增加功耗与发热。 | `git-ax07-g20xt` |

## 安装

1. 单版 ZIP 可直接导入。下载 Collection 合集后，只解压最外层一次。GitHub 自动生成的 Source code 压缩包不含驱动。
2. 在 Peanuts Native 的驱动管理器中导入所选 ZIP，选择对应名称，完全退出并重启应用。首次启动请等待缓存预热。
3. 如果出现闪烁、画面模糊或持续发热，可切回无后缀的 Turnip Gale 722 或之前使用的驱动并重启应用。

## 验证范围

本次发布沿用 G20、G20X、G20XT 的驱动库，仅更新安装包名称和描述。三版均通过 Peanuts DriverZip 的 JVM 导入及共存测试，改名后的安装包尚未单独上机复测。

在《勇者斗恶龙 VII Reimagined》、Peanuts Native 0.2.1、1×、关闭插帧的短测中，每版各取两个热状态为 0、每帧至少 1,400 次绘制的 5 秒窗口。三版按上表顺序分别为 26.90、27.85 和 28.05 FPS。每版仅一次运行，场景未逐帧对齐，ProMax 与 Pro 的差距仍需复测。

## 构建与署名

驱动基于 [ARMSX2 Turnip axfl3-007](https://github.com/bmdhacks/armsx2-turnip/tree/e7de771b6ae3b40c1c3888e7c7de569d2a6f83a7)。感谢 Mesa 和 ARMSX2 贡献者。安装包内的 MANIFEST.json 列出了构建参数、提交和补丁摘要。

[发布页](https://github.com/BaruaBee/Turnip-Gale-722/releases/tag/v1.0) · [校验文件](SHA256SUMS.txt) · [许可声明](MIT-Notice.txt) · [Mesa 许可说明](mesa-license.rst)
