# deeptide（AGH 社区插件）

把 [paean-ai/deeptide](https://github.com/paean-ai/deeptide)（npm `deeptide@0.11.8`，MIT）仓库里的 `skills/` 目录转换成 AGH 技能包。

上游仓库是 DeepTide 终端编码智能体的社区入口，CLI 本身只是 `@paean-ai/zero-cli` 的重定向；仓库里真正可复用的独特资产是十个 SKILL.md：它们把仓库里最强的示例（像素游戏、演示稿、数据看板）沉淀成可复用的写作方法。

## 提供的技能

| 技能 | 用途 |
| --- | --- |
| `pixel-art-code` | 用 Canvas/SVG/CSS 代码直接产出像素美术、精灵、图块与特效 |
| `premium-visual-style` | 设计有质感的视觉系统（配色、排版、层级、动效） |
| `html-deck-template` | 可投屏、可手机阅读、可导出 PDF 的 HTML 演示稿 |
| `roguelike-game-template` | Roguelike / 地牢 / 幸存者类 / 背包类玩法模板 |
| `casual-game-systems` | 放置、合成、背包、三消、塔防等休闲玩法循环 |
| `responsive-canvas-game` | 零依赖的桌面 + 移动端 Canvas 游戏外壳、输入与渲染 |
| `coding-agent-delivery` | 把本地改动交付成可评审的 PR、验证与风险说明 |
| `research-brief-delivery` | 决策级研究简报、对比备忘与行动方案 |
| `publish` | 把静态前端发布到 `*.clide.app`（纯托管或广场上架） |
| `remix` | 基于已发布作品（通常按 hash）混编出新游戏 |

## 安装

```sh
agh plugins add deeptide-0.11.8.tgz --yes
agh skills list
```

## 边界

- 插件只注册技能文档，不发起任何网络请求，也不需要凭据。
- `publish` / `remix` 描述的是上游 CLI 内置工具的操作流程；在 AGH 中它们是方法论指引，实际的发布与混编动作仍需使用者自己在对应站点或工具里完成。
- 技能正文按上游文本保留，代码示例中的 API、命令行与路径未做改写。
