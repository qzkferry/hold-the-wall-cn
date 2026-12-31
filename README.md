# 守住城墙 — 抵御尸潮（中文汉化网页版）

一款僵尸塔防网页小游戏：丧尸会叠成金字塔往上爬墙，你要不断用集装箱加高城墙、招募兵种、释放技能，守住防线。

> 本项目是 [gluberTH/hold-the-wall](https://github.com/gluberTH/hold-the-wall) 的中文汉化版，只翻译了界面文本并把 Tailwind 改为本地文件，玩法与代码逻辑未改动。
> 游戏创意来自 Studio Adept 的手游 *Hold The Wall: Zombie Siege*。原仓库未附带开源许可证，本项目仅供学习交流，请支持原作者。

## 在线游玩

👉 部署后地址：`https://<你的用户名>.github.io/hold-the-wall-cn/`

## 装成手机 App（PWA）

- **iPhone (Safari)**：打开链接 → 「分享」→「添加到主屏幕」
- **Android (Chrome)**：打开链接 → 右上角菜单 → 「添加到主屏幕」/「安装应用」

装好后可以离线玩。

## 玩法特色

- **丧尸金字塔**：敌人互相踩踏，沿着集装箱堆往上爬，越堆越高
- **7 种兵种**（每次 2 选 1 解锁）：步枪手、喷火兵、狙击手、迫击炮手、火箭兵、机枪手、特斯拉塔
- **加高城墙**：吊车吊装集装箱，+2.5 米，增加生命上限、修复耐久、提高金币收益
- **防御工事**：放电尖刺、紧急维修、点击炮塔、战利品补给
- **3 个战术技能**：凝固汽油弹、空袭、超频（2.2 倍射速）
- **关卡推进**：港口 → 码头 → 大桥 → 大坝 → 要塞，每 5 波一个区域，含 BOSS 波

## 操作

- 点击/按住战场开火（手动炮塔）
- 右侧面板升级兵种、加高城墙、购买工事
- 技能快捷键：`1` 凝固汽油弹、`2` 空袭、`3` 超频；空格暂停

## 汉化说明

- 每波僵尸数量改为原版的 **3 倍**（`waveTotal * 3`），僵尸血量改为 **2.5 倍**（`hpScale * 2.5`）
- 界面、单位名称、技能、提示、战斗飘字均已译为中文
- 数字格式改为 `zh-CN`，存档键改为 `hold_the_wall_cn_v1`
- `tailwind.js` 由 CDN 版本下载为本地文件，国内网络与离线 PWA 均可正常显示界面

## 文件结构

| 文件 | 说明 |
| --- | --- |
| `index.html` | 游戏本体（单文件 HTML + Canvas） |
| `tailwind.js` | 本地化的 Tailwind 浏览器脚本 |
| `manifest.json` | PWA 清单（中文名称） |
| `sw.js` | Service Worker，离线缓存 |
| `icon-*.png/svg` | 应用图标 |

## 部署到 GitHub Pages

1. 在 GitHub 新建仓库（如 `hold-the-wall-cn`）
2. 推送本目录内容到 `main` 分支
3. 仓库 **Settings → Pages**：Source 选 `Deploy from a branch`，分支 `main`，目录 `/ (root)`
4. 等待约 1 分钟，访问 `https://<用户名>.github.io/hold-the-wall-cn/`
