# 交接文档（2026-12-04 凌晨）

## 今晚在线站（gskard-document）改动汇总

### 新增页面
- `docs/dlc/rebirth.md` — DLC「重生」（3 神器 / 11 新增天赋 / 15 天赋调整 / 星界罗盘+22 塔罗 / 2 附魔）
- `docs/dlc/ef.md` — DLC「ef 魔改」（版本状态 / 构想天赋 / 9 类 126 张卡牌 / 超人体验卡 / 使用方式）
- `docs/kard/talent.md` — 天赋 33 个（数据源 `dialog/talent/main.json`）
- `docs/kard/entry.md` — 词条 17 个（数据源 `entry/词条效果全.md`）
- `docs/kard/enchantment.md` — 附魔 23 个（原版 9 + 神话 14，数据源 `dialog/xp_shop/enchantment/common.json` + `deify.json`）

### 原版页面
- `docs/kard/kards.md` — 词条跳转（31 处 `entry#` 链接，标题颜色保持原样 `<font color=...>**基本牌**</font>`）
- `docs/kard/artifact.md` — 讲述者三形态（语史/溯时/真解）、飞升形态分区展开

### 侧边栏
- 搞牌：介绍/卡牌/神器/词条/天赋/附魔/日志/致谢/反馈（position 1-9）
- DLC：重生（1）、ef 魔改（2）

## 数据源对照（关键）

| 内容 | 数据源 |
|---|---|
| 附魔（经验商店） | `data/kards/dialog/xp_shop/enchantment/common.json` + `deify.json`，逐组件（含颜色） |
| 天赋（33 个） | `data/kards/dialog/talent/main.json`（tooltip 组件） |
| ef 卡牌 | `data/kards/function/game/paiku/<类型>/<卡>.mcfunction` 的 `give` 命令 lore 组件 |
| ef 天赋 | `function/dialog/show/actions.mcfunction` + `player/talent/game_start.mcfunction` |
| 重生天赋调整 | 当前版 + zip 版 `dialog/talent/main.json` tooltip 原色 |
| 附魔书（extra_enchantment） | `function/shelf/<附魔>.mcfunction` 的 lore |

## 已知问题 / 待办

1. **ef 卡牌颜色**：标题为 `<p><b><span style="color:#5555FF">[名]</span> <span style="color:#55FFFF">费用</span></b></p>`（Docusaurus 标题内 HTML 不渲染颜色，所以不用 `###`），效果行按 lore 组件颜色。若线上显示无颜色，检查部署是否最新。
2. **部署延迟**：GitHub push 后 Netlify 需 1-2 分钟；用 `curl -x http://127.0.0.1:7897 -sL <url>` 验证产物里的 `style="color:#` 数量。
3. **artifact 页 curl 返回长度异常短**（1319 等）——响应被 PowerShell 截断，页面本身 200 正常。
4. 附魔页/天赋页/重生页的 `<font>` 标签可渲染颜色（artifact/kards 同款），ef 页用 `<span style>`。

## 常用命令

```powershell
# 构建
cd D:\GitHub\gskard-document; npm run build

# 推送（网络需要代理，端口 7897）
git config --global http.proxy http://127.0.0.1:7897
git config --global https.proxy http://127.0.0.1:7897
git -c http.sslBackend=openssl push origin main
git config --global --unset http.proxy; git config --global --unset https.proxy

# 线上验证
curl.exe -x http://127.0.0.1:7897 -sL https://hartgs.yw-games.top/docs/dlc/ef/ | Select-String 'style="color:#'
```

## 规则（用户强调）

- 只改用户要求的内容；不要动原版页面（kards.md/artifact.md 等）的既有格式。
- 颜色/文本/结构**以游戏内数据为准**，不自创。
- 交付前自查：颜色是否全、有无重复行、跨行是否断开、标题是否污染 TOC、数值是否对。
- 不用脚本批量生成后不再核对。
