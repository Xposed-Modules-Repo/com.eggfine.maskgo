<p align="center"><img src="https://raw.githubusercontent.com/EggFine/MaskGO/main/docs/images/banner-light.webp" alt="MaskGO，Android 应用隐私保护与访问审计" width="100%"></p>

MaskGO 是一款 LSPosed 隐私保护模块。你可以先查看应用访问了哪些接口，再单独设置它能读到的位置、号码、运营商、语言和时区。

[项目源码](https://github.com/EggFine/MaskGO) &emsp; [安装与常见问题](https://github.com/EggFine/MaskGO#快速开始) &emsp; [English](https://github.com/EggFine/MaskGO/blob/main/docs/i18n/README.en.md) &emsp; [反馈](https://github.com/EggFine/MaskGO/issues/new/choose)

<p align="center"><img src="https://raw.githubusercontent.com/EggFine/MaskGO/main/docs/images/app-light.webp" alt="MaskGO 首页、应用管理与分类策略" width="100%"></p>

## Canary 0.3.0

- **首页与审计**　查看今日调用和拒绝次数，点最近访问的应用查看明细。可按名称或包名筛选近 24 小时或 7 天的记录。
- **仅审计**　保留接口原始结果与系统异常，只记录调用次数、时间和处理结果。统计留在本机，不保存真实号码和坐标。
- **批量配置**　多选应用，套用「仅审计」「基础保护」「位置保护」「严格保护」或自己的模板。各应用保留已有的号码、坐标和地区资料。可撤销操作，也可恢复默认方案。
- **位置与地区**　提供 20 个地区预设、34 个城市及离线地图。可手动选点，或按约 1、5、10 公里网格降低定位精度。
- **高级规则**　按接口或系统属性搜索、逐项配置。Android 14 及以上支持 8 组 41 项规则，Android 13 支持 40 项。

## 安装与更新

需要 Android 13 及以上，以及支持 libxposed API 102 和远程偏好设置的 LSPosed。同签名的 Canary 0.2.1 可直接覆盖安装。

1. 安装 MaskGO，启用模块，只勾选要管理的应用。默认作用域为空。
2. 打开 MaskGO，确认首页的框架连接。在「应用」中选择目标，套用模板或编辑独立方案。
3. 显示「已同步」后，强行停止并重新打开目标应用。

仅审计会暂停替换和拒绝操作。使用严格保护时，依赖号码或位置的应用可能退出。如遇异常，请先在 LSPosed 中移除该应用的作用域，再重启它。

「设置」中可导出方案和自定义模板。备份含明文号码、坐标和包名，请妥善保管。访问记录不会写入备份。

MaskGO 只处理作用域内应用对已选 Android 接口的读取。实际网络出口、SIM 卡和漫游计费保持不变。后台受限时，统计可能延迟或漏记。

## English

MaskGO provides per-app profiles for location, phone number, carrier, language and time zone. Canary 0.3.0 adds a dashboard, an audit-only mode, reusable templates and multi-app controls. Audit-only mode preserves original results and exceptions. Counts stay on the device for up to seven days.

Requires Android 13 or later and LSPosed with libxposed API 102 and remote preferences. Select the apps to manage in LSPosed, choose a policy in MaskGO, then restart the affected apps after syncing. Canary builds are previews.
