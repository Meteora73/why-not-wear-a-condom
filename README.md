# 为什么不带套 · Why Not Wear a Condom

一场关于避孕、病原体与侥幸心理的生存射击。

单文件 HTML5 Canvas 游戏，无需安装、无需服务器，直接用浏览器打开 `index.html` 就能玩。

![游戏截图](screenshot.png)

## 在线游玩

部署到 GitHub Pages 后，地址形如：

`https://<你的GitHub用户名>.github.io/<仓库名>/`

## 操作

- `WASD` / 方向键：移动
- `SHIFT`：冲刺
- 鼠标：瞄准
- `R`：主武器大招
- `TAB`：病毒图鉴（图鉴里可以点「挑战这个 BOSS」）
- `ESC`：暂停 / 状态面板
- `M`：静音 / 恢复
- `1-6`：选卡阶段丢弃副武器

## 内容

- 30 关，每 3 关一个病原体 BOSS，共 10 个 BOSS，最终 BOSS 为艾滋病病毒。
- 6 种主武器，主武器没有独立等级，威力随角色等级成长。
- 12 种副武器，6 个槽位，只在选卡阶段可丢弃。
- 多结局：被精子抓住 → 受精结局；被病原体杀死 → 对应感染科普结局；击败最终 BOSS → 成功避孕。
- 病毒图鉴包含传播途径、常见表现、处理要点和应对提示。
- 游戏内科普内容不构成医疗建议，如有需要请及时就医。

## 部署到 GitHub Pages（不用命令行）

1. 在 GitHub 新建一个 **Public** 仓库，例如 `why-not-wear-a-condom`。
2. 把这个文件夹里的 `index.html`、`screenshot.png`、`.nojekyll`、`README.md` 上传到仓库根目录。
3. 打开仓库 **Settings → Pages**。
4. **Build and deployment → Source** 选 **Deploy from a branch**。
5. **Branch** 选 `main`，目录选 `/ (root)`，点 **Save**。
6. 等 1–2 分钟，页面会显示 `https://<用户名>.github.io/<仓库名>/`。

> 注意：GitHub Pages 对 **Public** 仓库免费；Private 仓库开 Pages 需要 GitHub Pro/Team。

## 用 Git 命令行部署

在本文件夹中执行：

```bash
git init
git add .
git commit -m "deploy: why not wear a condom"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

然后到仓库 **Settings → Pages**，选择 `main` 分支的 `/ (root)` 保存即可。

## 本地运行

直接双击 `index.html`，或用任意静态文件服务器打开。游戏不依赖任何外部资源。