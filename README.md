# PBZ ModCenter

[![简体中文](https://img.shields.io/badge/简体中文-FFE000?style=for-the-badge&logoColor=black)](#zh-cn) [![English](https://img.shields.io/badge/English-24292F?style=for-the-badge)](#en)

<a name="zh-cn"></a>

## 影之刃零 · MOD 中心

在游戏内切换角色、搭配武器外观和语音，或用拍照模式记录战斗瞬间。这个仓库为 **PBZ MOD 整包**提供版本信息，不包含游戏本体、MOD 安装包或工程源码。

[更新站点](https://fbthust.github.io/PBZ-ModCenter/) · [查看版本清单](./version.json) · [English ↓](#en)

### 1.0.1 · 2026-12-26 · Build 10001

新增聂菲斯、莱西娅、艾维文娜三张角色卡、艾维文娜中文语音包和四款武器外观。修复部分武器的异常吸附，优化角色材质，并开放自定义渲染设置。

升级时请同时更新 `ProjectPBZ` 和 `platform`，不要漏装新增的 `PBZRuntimeBridge`。[查看完整更新日志和武器对应表](./CHANGELOG.md#zh-cn)

**获取整包**：[新手盒子](https://www.wclbox.com/games/212/modSearchItem/1328087) · [玩家动力](https://www.wanjiadongli.com/mods/358857) · [Nexus Mods](https://www.nexusmods.com/phantombladezero/mods/2100)

### 游戏内功能

| 功能 | 可以做什么 |
| :--- | :--- |
| 角色 | 搜索和筛选角色卡，切换角色外观，调整体型缩放，开关专属待机动画。 |
| 武器 | 按武器类型浏览外观，查看已启用的替换，或恢复原版外观。 |
| 语音 | 试听并选择语音包，开启「语音跟随角色」后随角色切换，也可恢复原声。 |
| 拍照模式 | 在跟随与巡航之间切换，用时间回溯选取瞬间，再调整焦距、景深、滤镜和曝光。 |
| 第一人称 | 通过小工具轮盘切换视角，近距离查看手持武器和待机动作。 |
| 设置与辅助 | 切换管理界面的中英文、重绑定快捷键，设置锁血阈值和低血量音乐。 |

具体角色、武器和语音以已安装的整包为准。

### 如何检查更新

打开 **模组管理 → 设置 → 检查更新 → 立即检查**。手动检查不会更改自动检查偏好。更新检测按整包构建号比较，不单独更新角色卡或武器。

[版本清单](./version.json)中的 `enabled: false` 表示未启用更新推送；`channels: []` 表示没有可用的下载渠道。**清单中有版本号不代表安装包已发布。**

---

<a name="en"></a>

## Phantom Blade Zero · Mod Center

[![简体中文](https://img.shields.io/badge/简体中文-FFE000?style=for-the-badge&logoColor=black)](#zh-cn) [![English](https://img.shields.io/badge/English-24292F?style=for-the-badge)](#en)

Switch characters, pair them with weapon skins and voice packs, or capture a moment in combat with Photo Mode. This repository hosts **update information for the complete PBZ MOD package**. It does not contain the game, mod installers, or project source code.

[Update site](https://fbthust.github.io/PBZ-ModCenter/) · [Version manifest](./version.json) · [简体中文 ↑](#zh-cn)

### 1.0.1 · 2026-12-26 · Build 10001

This update adds three character cards, a Chinese voice pack and four weapon skins. It also fixes unintended weapon snapping, optimizes character materials and adds customizable rendering settings.

Update both `ProjectPBZ` and `platform` to include the new `PBZRuntimeBridge` module. [Read the full changelog and weapon compatibility table](./CHANGELOG.md#en)

**Get the full package:** [ModBox](https://www.wclbox.com/games/212/modSearchItem/1328087) · [PlayerPower](https://www.wanjiadongli.com/mods/358857) · [Nexus Mods](https://www.nexusmods.com/phantombladezero/mods/2100)

### In-game features

| Feature | What you can do |
| :--- | :--- |
| Characters | Search and filter character cards, switch appearances, adjust body scale, and toggle character-specific idle animations. |
| Weapons | Browse skins by weapon type, review active replacements, or restore the original appearance. |
| Voices | Preview and select voice packs, switch voices automatically with your character, or restore the original voice. |
| Photo Mode | Switch between follow and free camera, rewind to the frame you want, then adjust focal length, depth of field, filters, and exposure. |
| First-person view | Use the utility wheel to see equipped weapons and idle animations from your character’s perspective. |
| Settings and assists | Switch the manager between Chinese and English, rebind shortcuts, set a minimum health threshold, and choose low-health music. |

Available characters, weapons, and voices depend on the package you have installed.

### How to check for updates

Open **Mod Manager → Settings → Check for updates → Check now**. A manual check leaves your automatic check preference unchanged. The manager compares build numbers for the entire package, not individual character cards or weapons.

In the [version manifest](./version.json), `enabled: false` means update notifications are disabled, and `channels: []` means no download channels are listed. **A version number alone does not indicate a published download.**
