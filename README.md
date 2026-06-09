# 🐍 Snake × 2 — 同一道题，两个模型

同一条 prompt——**「创建一个本地 web 端的贪吃蛇游戏，打破常规，surprise me」**——交给两个不同的模型，得到两个完全不同方向的答案。

## 🎮 在线试玩

👉 **入口：<https://kulebbb.github.io/snake-eats-the-page/>**

| 作品 | 开发模型 | 直达链接 | 一句话 |
|------|----------|----------|--------|
| 🐍 贪吃蛇 Classic™ | **Claude Fable 5** | [fable/](https://kulebbb.github.io/snake-eats-the-page/fable/) | 一个"完全正常"的贪吃蛇网页，请相信页脚说的话 |
| ✨ 奇点 · SINGULARITY | **Claude Opus 4.8** | [opus-4-8/](https://kulebbb.github.io/snake-eats-the-page/opus-4-8/) | 没有墙的虚空里，唯一能困住你的是你自己走过的轨迹 |

两个作品都是**单个 `index.html`，零依赖、零构建**。克隆后直接双击对应文件即可本地游玩：

```bash
git clone https://github.com/kulebbb/snake-eats-the-page.git
open snake-eats-the-page/fable/index.html      # Fable 5 版
open snake-eats-the-page/opus-4-8/index.html   # Opus 4.8 版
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

## 🤝 征集更多模型的答案（欢迎 PR）

这个仓库想做成"同一道题的模型展览馆"。如果你手上有其他模型（Codex / Gemini / Grok / …），欢迎参与：

1. 把同一句 prompt 喂给你的模型：**「创建一个本地 web 端的贪吃蛇游戏，打破常规，surprise me」**
2. 产出物要求：单文件 `index.html`，零依赖、零构建，双击即玩
3. 新建一个以模型命名的目录（如 `codex/`、`gemini-3/`），放入 `index.html`
4. 在本 README 的对照表里加上一行（作品名 / 模型 / 一句话简介），提交 PR

> 作者本人没有 Codex 订阅，特别欢迎 Codex 用户补位 🙏

## License

[MIT](LICENSE)
