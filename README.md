# 薛氏翻花笺 V2.5 · 群贤雅集

手机优先的古典诗词配对游戏。打开 `index.html` 即可运行；GitHub Pages 部署后可把链接发给朋友。

## 诗词库

当前共 5170 组不重复诗句配对、23 个专场。每局从所选专场的完整题库随机抽取：初识 6 组、雅集 13 组、问道 18 组，不重复抽取相同句子。

- 李贺：956 组，来源卷次共整理 188 首。
- 李商隐：2449 组，来源卷次共整理 550 首。
- 王安石：736 组，保留上一版扩充内容。

新增李贺、李商隐专场，均保留作品篇名。抽取规则：只在原始文本的同一段落内识别相邻五言或七言诗句，按原顺序两句一组；不跨段拼接，过滤重复诗句、残缺段和不符合牌面字数的文本。源数据本身可能存在缺文或异文，因此本题库属于可玩性选录，不代表校勘本或全集。

## 数据来源与许可

李贺、李商隐文本取自 [chinese-poetry/chinese-poetry](https://github.com/chinese-poetry/chinese-poetry) 项目《御定全唐诗》JSON：李贺卷三百九十至三百九十四（390–394），李商隐卷五百三十九至五百四十一（539–541）。项目仓库采用 MIT License；本项目保留以下许可声明：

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

繁体转简体参考 [OpenCC](https://github.com/BYVoid/OpenCC) 的 TSCharacters 与 TSPhrases 词表（Apache-2.0）。繁简转换可能有语境歧义，尚未逐字人工校勘。

## 游戏规则与挑战

- 同句配对或上下句配对；对句模式仅允许同组不同句。
- 牌阵使用确定性随机种子，同一挑战码生成同一牌序。
- 随机约束发牌保证开场有一组普通上下句可配，并存在至少一条清台路径；玩家任意操作仍可能陷入僵局。
- 诗词库或发牌规则更新后挑战码版本变更为 FH8，旧版本挑战码不兼容。
- 暂无云端排行榜，战报可手动分享。

V2.5 发牌模拟：6,900 组专场、难度、模式和随机种子组合通过结构、确定性、开场配对及清台路径检查。
