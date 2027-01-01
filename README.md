# Turnip Gale 722 Pro · v1.3

**Adreno 722 · Android ARM64 · API 29+ · KGSL**

[下载 Pro v1.3](https://github.com/BaruaBee/Turnip-Gale-722/releases/download/v1.3/Turnip-Gale-722-v1.3-Pro.zip) · [校验值](SHA256SUMS.txt) · [普通版 v1.2](https://github.com/BaruaBee/Turnip-Gale-722/releases/download/v1.2/Turnip-Gale-722-v1.2.zip) · [旧版与回退](https://github.com/BaruaBee/Turnip-Gale-722/releases/tag/v1.2)

本次仅更新 Pro。画面覆盖范围变化后，驱动会更快重新比较分块与直写耗时。重复绘制减少了状态检查，管线缓存命中时减少了临时内存分配。自动 VRS 和 Push 快照复用默认关闭。

## 掌机实测

![1080p GPU P99 耗时对比。持续满载降低 8.42%，覆盖范围切换降低 8.91%，恢复全屏后前 120 轮降低 15.14%。](docs/pro-v1.3-p99.png)

Retroid Pocket Duo Lite Plus，Vulkan 离屏测试。对照为上一掌机版 `g722p2v`。柱长取各次 P99 的中位数，降幅按新旧配对计算后取中位数。

60 秒满载吞吐提高 **2.15%**，峰温均值从 61.3°C 升至 61.9°C。720p 密集绘制短测 P99 上升 18.0%，加长复测上升 0.28%。实际游戏帧率和功耗因负载而异。

## 安装

在 Peanuts Native 中打开 **Graphics → GPU driver → Pick a zip file**，直接选择下载的驱动 ZIP。下次启动游戏时生效。若某款游戏单独指定了驱动，请检查该游戏的设置。启动日志标识为 `git-g722p2x`。

[发布说明](https://github.com/BaruaBee/Turnip-Gale-722/releases/tag/v1.3) · [v1.2 安装与选项](https://github.com/BaruaBee/Turnip-Gale-722/blob/v1.2/README.md)

## 来源与许可

由 [BaruaBee](https://github.com/BaruaBee) 维护的非官方定制驱动，基于 Mesa Turnip 27.0.0-devel 与 [ARMSX2 Turnip axfl3-012](https://github.com/bmdhacks/armsx2-turnip/tree/cc5337883e406771e0172ff32e2df22fdc926bf8)。构建信息见安装包中的 `MANIFEST.json`。

[许可声明](MIT-Notice.txt) · [Mesa 许可说明](mesa-license.rst)
