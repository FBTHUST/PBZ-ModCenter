# PBZ MOD · 更新日志 / Changelog

[简体中文](#zh-cn) · [English](#en) · [返回首页 / Overview](./README.md)

<a name="zh-cn"></a>

## 1.0.1 · 角色与武器更新、渲染优化

**2026-12-26 · Build 10001**

- **角色与语音**：新增聂菲斯、莱西娅、艾维文娜三张角色卡，新增艾维文娜中文语音包。
- **武器握持**：调整部分武器的手部 IK，使手掌更贴合握柄，修复武器异常吸附。
- **画面与性能**：优化角色材质，改善部分场景的帧率。可在「设置 → 渲染设置」中选用预设，或自行调整参数。
- **外观同步**：妙手飞刀、幻影角色和召唤武器的外观由新模块 `PBZRuntimeBridge` 统一处理。

### 新增武器外观

在「武器」页启用外观后，装备右栏对应的原武器即可生效。

| 外观 | 对应原武器 |
| :--- | :--- |
| 唤月 / 聚合工业 | 乱莺铸魂 |
| 唤月 | 乱莺 |
| 宏愿 | 紫冥剑 |
| 青霆剑 | 天玄青铜剑 |

**获取整包**：[新手盒子](https://www.wclbox.com/games/212/modSearchItem/1328087) · [玩家动力](https://www.wanjiadongli.com/mods/358857) · [Nexus Mods](https://www.nexusmods.com/phantombladezero/mods/2100)

**从 1.0.0 升级**：退出游戏和语音播放器，备份自定义音乐。把整包内 `PBZ` 下的 `ProjectPBZ` 和 `platform` 一并合入游戏根目录。若曾安装独立测试模块 `PBZLyciaDaggerFlight`、`PBZPhantomBody` 或 `PBZSummonVisuals`，请先停用它们，避免与新模块重复运行。

### 1.0.0 · 2026-12-20 · Build 10000

新增终末地角色卡和武器外观。

---

<a name="en"></a>

## 1.0.1 · New characters, weapon skins and rendering options

**2026-12-26 · Build 10001**

- **Characters and voices:** Added character cards for 聂菲斯, 莱西娅 and 艾维文娜, plus a Chinese voice pack for 艾维文娜.
- **Weapon handling:** Adjusted hand IK to improve grip alignment and fixed unintended weapon snapping.
- **Graphics and performance:** Optimized character materials to improve frame rates in some scenes. Choose a preset or fine-tune individual options in **Settings → Rendering**.
- **Visual effects:** The new `PBZRuntimeBridge` module keeps thrown daggers, phantoms and summoned weapons in sync with your selected appearances.

### New weapon skins

Enable a skin in **Weapons**, then equip the matching base weapon. The table uses the in-game Chinese names.

| Skin | Base weapon |
| :--- | :--- |
| 唤月 / 聚合工业 | 乱莺铸魂 |
| 唤月 | 乱莺 |
| 宏愿 | 紫冥剑 |
| 青霆剑 | 天玄青铜剑 |

**Get the full package:** [ModBox](https://www.wclbox.com/games/212/modSearchItem/1328087) · [PlayerPower](https://www.wanjiadongli.com/mods/358857) · [Nexus Mods](https://www.nexusmods.com/phantombladezero/mods/2100)

**Upgrading from 1.0.0:** Close the game and voice player, then back up your custom music. Merge both `ProjectPBZ` and `platform` from the package’s `PBZ` folder into the game root. If you tested the standalone `PBZLyciaDaggerFlight`, `PBZPhantomBody` or `PBZSummonVisuals` modules, disable them before using the new bridge.

### 1.0.0 · 2026-12-20 · Build 10000

Added Endfield character cards and weapon skins.
