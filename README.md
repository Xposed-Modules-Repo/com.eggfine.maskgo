<p align="center"><img src="https://raw.githubusercontent.com/EggFine/MaskGO/main/docs/images/banner-light.webp" alt="MaskGO，Android 应用隐私保护与访问审计" width="100%"></p>

MaskGO 是一款 LSPosed 隐私保护模块。你可以单独设置每个应用能读到的位置、手机号码、运营商、语言和时区，并在本机查看访问统计。

[项目源码](https://github.com/EggFine/MaskGO) &emsp; [安装与常见问题](https://github.com/EggFine/MaskGO#快速开始) &emsp; [English](https://github.com/EggFine/MaskGO/blob/main/docs/i18n/README.en.md) &emsp; [反馈](https://github.com/EggFine/MaskGO/issues/new/choose)

<p align="center"><img src="https://raw.githubusercontent.com/EggFine/MaskGO/main/docs/images/app-light.webp" alt="地区与位置、替换规则、访问审计" width="100%"></p>

## 功能

- **独立方案**　从默认方案创建应用专用配置，按需调整地区、语言、时区、号码和运营商。
- **离线地图**　支持 20 个地区预设、34 个城市、手动坐标和地图选点。位置可按约 1、5 或 10 公里网格降低精度。
- **规则管理**　可单独选择 API，或按名称和属性搜索后批量调整。Android 14 及以上可用 41 项，Android 13 可用 40 项。
- **访问审计**　按应用查看最近 24 小时或 7 天的统计。记录留在本机，不保存原始号码和坐标。
- **方案备份**　允许导出及恢复方案。备份含明文号码、坐标和包名，请勿公开分享。

## 安装

需要 Android 13 及以上，以及支持 libxposed API 102 和远程偏好设置的 LSPosed。

1. 安装 MaskGO，启用模块，只勾选要管理的应用。默认作用域为空。
2. 打开 MaskGO，确认框架连接，在「应用」中点选目标并调整策略。
3. 显示「已同步」后，强行停止并重新打开目标应用。

新方案默认启用所有可用规则。导航、叫车和运动记录可能依赖真实位置，请按需关闭相应规则。若目标应用异常，请移除其作用域并重启。

MaskGO 只处理已选应用中的特定 Android API。它不会改变实际网络出口、系统设置、SIM 卡或漫游计费。后台受限时统计可能延迟或漏记。

## English

MaskGO lets you configure per-app privacy profiles for location, phone number, carrier, language and time zone. Access counts stay on your device for up to seven days. Android 13 or later and LSPosed with libxposed API 102 and remote preferences are required. Select only the apps you want to manage and restart them after syncing. Canary builds are previews.
