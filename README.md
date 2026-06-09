# 🐍 Snake Eats The Page

> 一个**完全正常**的贪吃蛇网页。蛇住在棋盘里，苹果长在棋盘里，一切都发生在棋盘里。请放心游玩。
>
> 页脚保证：本页面绝对安全，蛇 100% 不会逃出棋盘。

![看起来很正常](docs/screenshot-normal.png)

## 🎮 在线试玩

👉 **<https://kulebbb.github.io/snake-eats-the-page/>**

或者本地玩：克隆仓库后直接双击 `index.html`，零依赖、零构建、零安装。

```bash
git clone https://github.com/kulebbb/snake-eats-the-page.git
open snake-eats-the-page/index.html
```

## 操作

| 按键 | 作用 |
|------|------|
| 方向键 / WASD | 移动 |
| 空格 | 暂停 |
| M | 静音 |
| R | 重开 |

移动端支持滑动操作。

**唯一的建议：吃满 4 个苹果，并相信页脚说的话。**

## ⚠️ 剧透（想自己体验请勿展开）

<details>
<summary>点击展开</summary>

第 4 个苹果下肚，蛇会撞裂棋盘、整页震动，然后爬出 canvas——**整张网页都是食物**：

![它出来了](docs/screenshot-spoiler.png)

- 标题、导航、说明文字（中文按两个字一口）、得分板、广告位、连棋盘本身都能吞掉
- 每吃一口，浏览器标签页的标题也会少一个字，最后只剩一个 🐍
- favicon 会从 🍎 变成 🐍
- 屏幕边缘可以穿越——蛇已经不守规矩了，但咬到自己还是会死
- 把页面吃光后，还有最后一道菜：右上角你自己的计分板

</details>

## 技术

- 单个 `index.html`，原生 JavaScript + Canvas，无任何依赖
- 第二阶段直接以真实 DOM 元素为食物（`getBoundingClientRect` 碰撞检测，吃掉的元素只隐藏不移除，保证布局稳定）
- 音效由 Web Audio API 实时合成（咀嚼声 = 白噪声 + 低通滤波）

## License

[MIT](LICENSE)
