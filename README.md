# 薛氏翻花笺 · 花笺雅集

手机优先的古典诗词配对游戏，无需注册或后端服务。

[在线游玩](https://xiaoqing-wu02.github.io/fanhuajian/)

## V2.4.1 — 诗笺扩容与可解发牌

- 诗词库共 1778 组，21 个专场；王安石专场 736 组（原 49 组，新增 600 组诗和 87 组词）。
- 所有难度从所选专场全库抽取，初识 6 组、雅集 13 组、问道 18 组；各自生成 52、108、110 张牌。随机无放回，并排除同局中重复诗句。
- 以随机种子生成具有可解路径的牌阵。开局至少有一组普通上下句可配，至少有一种消除顺序能够清空明笺；任意玩家操作并不保证成功。
- 结算页可选择原牌局重试或同专场随机新牌局。好友挑战码版本 FH7；旧挑战码不可混用。
- 6,300 个种子/专场/难度/模式组合的发牌及解法模拟通过；尚未对新版逐台手机做触控实测。

## 文本与图像来源

王安石新增诗句取自 [chinese-poetry](https://github.com/chinese-poetry/chinese-poetry) 的宋诗 `poet.song.31000.json`、`poet.song.32000.json`、`poet.song.33000.json` 及宋词 `ci.song.1000.json`（MIT）。从原文筛选相邻句、去重、保留篇名；繁简转换参考 [OpenCC](https://github.com/BYVoid/OpenCC)（Apache-2.0）词表，未逐字专业校勘。扇面素材为用户提供图像经分割提取，作者、馆藏与授权未独立确认。

### chinese-poetry MIT notice

```text
The MIT License (MIT)

Copyright (c) 2016 JackeyGao

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```
