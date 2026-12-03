---
title: GSK-Runis 版差异对照
---

# GSK-Runis 版差异对照

对比对象：

| 版本 | 说明 |
|---|---|
| **原版** | 当前在线站描述的版本（工作区 `GSkard-Datapack`） |
| **GSK-Runis 版** | 下载包 `GSkard-Datapack.zip`，描述：`GSK-Runis \| 原版大厅开局 · 战斗地图自选神器 · 按钮光效开关 · 掉落修复 · 加成查询 \| Minecraft 1.21.11 \| 原作者 Hart_GS` |

文件规模：原版 2185 个文件，GSK-Runis 版 2797 个，**净增 634 个**。

## 一、新增命名空间

| 命名空间 | 文件数 | 内容 |
|---|---|---|
| `gsk_artifacts` | 81 | 神器自选系统（`choose` / `preview` / `page` / `draw` / `team` / `ui`） |
| `gskard_staff` | 48 | 法杖视觉系统（冲刺/攻击/使用动画、粒子、物品模型） |
| `gsk_status` | 31 | 状态查询（属性 / 装备 / 物品 / 死亡统计） |
| `gsk_teams` | 24 | 队伍系统（选队 / 确认 / 重开 / 人数管理） |
| `gsk_fixes` | 5 | 修复（护符等） |

## 二、卡牌与天赋差异

| 位置 | 变化 |
|---|---|
| `kards/function/game` | +298 个文件（新卡牌逻辑、衍生牌、判定重构） |
| `kards/function/game/yansheng` | 新增衍生牌目录（塔罗等） |
| `kards/dialog/paiku/yansheng/tarot.json` | 新增塔罗牌 dialog |
| `kards/dialog/talent/free_2~8.json`、`free.json` | 新增 8 个天赋自选/免费天赋 dialog |
| `kards/dialog/wangzhibaoku/asijiazhidezhi.json` 等 | 新增 3 个神器 dialog |
| `kards/enchantment/shengguang.json`、`youying.json` | 新增附魔 |
| `kards/enchantment/feishenghufu/baozuan.json`、`suiguzhe.json` | 新增飞升护符强化 |
| `kards/function/gsk_legend` | +101 文件，传奇武器系统（成长 / 觉醒 / 追踪 / 粒子 / 修复） |
| `kards/function/guns` | 新增枪械系统（G36K 等） |
| `kards/function/lobby` | 大厅系统（速度 / bossbar / 颜色） |
| `kards/function/music` | 音乐系统（开始 / 停止 / 死亡音乐） |

## 三、系统级改动

### 神器获取方式

- 原版：宝库抽奖（`wangzhibaoku`）
- Runis：**自选**（`gsk_artifacts` 提供预览 / 分页 / 队伍选神器 / 确认流程）

### 队伍与开局

- 原版：固定红蓝队
- Runis：`gsk_teams` 选队 + 确认 + 重开/重进恢复，配合 `gsk_artifacts` 在战斗地图自选神器

### 状态与查询

- 原版：无独立查询
- Runis：`gsk_status` 提供属性、装备、物品、死亡统计的查询界面

### 法杖视觉

- 原版：仅有物品模型
- Runis：`gskard_staff` 提供攻击/使用/消耗的 advancement 触发 + 动画 + 粒子

## 四、当前版本保留的内容

以下是在原版基础上做的修改，Runis 版已包含（zip 内也带 `docs/讲述者三形态.md`）：

- 讲述者三形态（语史 / 溯时 / 真解）
- 时停 buff（`custom_buff:shiting`）
- 词条 `[火焰]` → `[燃烧]` 统一更名
- 讲述者切换 bossbar、故事系统

## 五、合并建议

1. 先对比 `kards/function/game` 的 298 个新文件，确认哪些是新增卡牌、哪些是重构（避免覆盖现有卡牌逻辑）
2. `gsk_artifacts` / `gsk_teams` / `gsk_status` 是独立命名空间，可以整体合并，只需处理入口调用
3. `gskard_staff` 与现有资源包 `gskard_staff` 模型对应，需要同步资源包
4. `gsk_legend`（传奇武器）和 `guns`（枪械）改动最大，建议单独分支验证
