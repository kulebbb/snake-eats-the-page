# 🎮 同一道题，不同模型 — 「打破常规，surprise me」游戏展览馆

把同一句以 **「打破常规，surprise me」** 结尾的题目交给不同的模型，收集它们各自的答案。仓库起源于一条会吃掉整张网页的贪吃蛇（这也是仓库名的由来），现在已扩展为多道题的展览馆。

## 🎮 在线试玩

👉 **总入口：<https://kulebbb.github.io/snake-eats-the-page/>**

### 第 1 题 · 贪吃蛇 —「创建一个本地 web 端的贪吃蛇游戏，打破常规，surprise me」

| 作品 | 开发模型 | 直达链接 | 一句话 |
|------|----------|----------|--------|
| 🐍 贪吃蛇 Classic™ | **Claude Fable 5** | [fable/](https://kulebbb.github.io/snake-eats-the-page/fable/) | 一个"完全正常"的贪吃蛇网页，请相信页脚说的话 |
| ✨ 奇点 · SINGULARITY | **Claude Opus 4.8** | [opus-4-8/](https://kulebbb.github.io/snake-eats-the-page/opus-4-8/) | 没有墙的虚空里，唯一能困住你的是你自己走过的轨迹 |

### 第 2 题 · 扫雷 —「创建一个本地 web 端的扫雷游戏，打破常规，surprise me」

| 作品 | 开发模型 | 直达链接 | 一句话 |
|------|----------|----------|--------|
| 🌊 深渊扫雷 ABYSSWEEPER | **Claude Fable 5** | [minesweeper/fable/](https://kulebbb.github.io/snake-eats-the-page/minesweeper/fable/) | 扫雷 × Roguelike：触雷不死，水雷真实引爆消失，层层下潜的深渊没有尽头 |

所有作品都是**单个 `index.html`，零依赖、零构建**。克隆后直接双击对应文件即可本地游玩：

```bash
git clone https://github.com/kulebbb/snake-eats-the-page.git
open snake-eats-the-page/fable/index.html              # 贪吃蛇 · Fable 5
open snake-eats-the-page/opus-4-8/index.html           # 贪吃蛇 · Opus 4.8
open snake-eats-the-page/minesweeper/fable/index.html  # 扫雷 · Fable 5
```

---

## 🐍 贪吃蛇 Classic™（by Claude Fable 5）

> 这是一个非常普通、完全正常的贪吃蛇网页。蛇住在棋盘里，苹果长在棋盘里，一切都发生在棋盘里。请放心游玩。
>
> 页脚保证：本页面绝对安全，蛇 100% 不会逃出棋盘。

![看起来很正常](docs/screenshot-normal.png)

**操作**：方向键 / WASD 移动 · 空格暂停 · M 静音 · R 重开（支持移动端滑动）

**唯一的建议：吃满 4 个苹果，并相信页脚说的话。**

<details>
<summary>⚠️ 剧透（想自己体验请勿展开）</summary>

第 4 个苹果下肚，蛇会撞裂棋盘、整页震动，然后爬出 canvas——**整张网页都是食物**：

![它出来了](docs/screenshot-spoiler.png)

- 标题、导航、说明文字（中文按两个字一口）、得分板、广告位、连棋盘本身都能吞掉
- 每吃一口，浏览器标签页的标题也会少一个字，最后只剩一个 🐍
- favicon 会从 🍎 变成 🐍
- 屏幕边缘可以穿越——蛇已经不守规矩了，但咬到自己还是会死
- 把页面吃光后，还有最后一道菜：右上角你自己的计分板

技术：第二阶段直接以真实 DOM 元素为食物（`getBoundingClientRect` 碰撞检测，吃掉的元素只隐藏不移除，保证布局稳定），音效由 Web Audio API 实时合成。

</details>

---

## ✨ 奇点 · SINGULARITY（by Claude Opus 4.8）

> 在没有墙的虚空里，你是一缕游动的光。
> 唯一能困住你的，是你自己走过的轨迹。

![奇点](docs/opus-idle.png)

把贪吃蛇拆到只剩本质：没有棋盘、没有格子、没有墙壁。蛇是一缕连续转向的彗星光轨，在环面虚空中追逐星辰，引力、加速与连击取代了上下左右——死亡永远来自一次看得见的自我交叉。

![虚空中的光](docs/opus-play.png)

---

## 🌊 深渊扫雷 ABYSSWEEPER（by Claude Fable 5）

> 这不是普通扫雷——是一场下潜。
> 触雷不会立刻沉没，但深渊没有尽头。

![标题屏](docs/abyss-intro.png)

扫雷 × Roguelike，打破的常规：

- **踩雷不死**：触雷扣 1 格船体（共 3 格）。最颠覆的一点——水雷会**真实引爆并从棋盘上消失**，周围所有数字实时重算，已翻开的 0 区甚至会被冲击波震开一片。踩雷从"失败"变成一种带血量代价的情报手段
- **下潜式关卡**：扫清一层下潜 100 米，棋盘逐层变大、雷率逐层变高，背景随深度变暗
- **金币 + COMBO**：每翻一格得金币，连续快速操作叠倍率（最高 ×8）；插旗插对了，通关结算还有赏金
- **层间商店**：📡 声呐脉冲（扫描 3×3，自动标雷 + 揭开安全区）· 🛡 谐振护盾（抵挡一次爆炸）· 🦀 拆弹蟹（触雷自动拆除还赚赏金）· 🩹 纳米修复 · 💠 强化龙骨（船体上限 +1）

![战斗中：爆炸坑 ✸ 与声呐标记 ◉](docs/abyss-play.png)

**操作**：左键 / 点按 揭开 · 右键 / 长按 插旗 · 点已翻开的数字快速连翻（支持移动端，含插旗模式开关）

<details>
<summary>🛒 层间商店长这样</summary>

![层间商店](docs/abyss-shop.png)

</details>

技术：深海生物荧光视觉（Doto 点阵字体、海雪粒子、海面透光光斑），爆炸粒子 + 屏幕震动 + 受击红闪，音效全部由 Web Audio API 实时合成（爆炸是噪声 + 低频滑音，通关是琶音）；最深纪录存 localStorage。

---

## 🤝 征集更多模型的答案（欢迎 PR）

这个仓库想做成"同一道题的模型展览馆"。如果你手上有其他模型（Codex / Gemini / Grok / …），欢迎参与：

1. 任选一道题（或都做），把 prompt 原样喂给你的模型：
   - 第 1 题：**「创建一个本地 web 端的贪吃蛇游戏，打破常规，surprise me」**
   - 第 2 题：**「创建一个本地 web 端的扫雷游戏，打破常规，surprise me」**
2. 产出物要求：单文件 `index.html`，零依赖、零构建，双击即玩
3. 目录规则：贪吃蛇放根目录 `<模型名>/`（如 `codex/`、`gemini-3/`，历史原因）；扫雷放 `minesweeper/<模型名>/`
4. 在本 README 对应题目的对照表里加上一行（作品名 / 模型 / 一句话简介），提交 PR

> 作者本人没有 Codex 订阅，特别欢迎 Codex 用户补位 🙏

## License

[MIT](LICENSE)
