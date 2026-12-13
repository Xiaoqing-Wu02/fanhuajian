# 薛氏翻花笺 V2.10 · 群贤雅集

手机优先的古典诗词配对游戏。打开 `index.html` 即可运行；GitHub Pages 部署后可把链接发给朋友。

## 诗词库

当前有 31 个专场；群贤雅集混合题库有 9484 组不重复诗句配对。每局从所选专场的完整题库随机抽取：初识 6 组、雅集 13 组、问道 18 组，不重复抽取相同句子。

- 李贺：956 组，来源卷次共整理 188 首。
- 李商隐：2449 组，来源卷次共整理 550 首。
- 王安石：1508 组（V2.7 在 V2.6 基础上再新增 347 组，涉及 166 个此前未收录篇名；在规则筛选的 485 组候选上逐组审阅，侧重山水闲居、离别怀人、晚年感怀及有情感的咏史诗，排除 V2.6 删除的旧句和现有句子的常见繁简异体重复，保留此前 1161 组）。
  - V2.6 历史选录：1161 组（原 736 组，人工逐组审阅旧库后删除 225 组偏政务、颂圣、套语、抽象说理或重复的诗句，新增 650 组，其中涉及 446 个此前未收录的篇名）。保留具有身世之感、历史悲慨与真实情绪的政治题材，如《六年》《和惠思韵二首·蝉》。新增选录使用情感、意象和篇名规则辅助筛选，非逐句校勘。

新增李贺、李商隐专场，均保留作品篇名。抽取规则：只在原始文本的同一段落内识别相邻五言或七言诗句，按原顺序两句一组；不跨段拼接，过滤重复诗句、残缺段和不符合牌面字数的文本。源数据本身可能存在缺文或异文，因此本题库属于可玩性选录，不代表校勘本或全集。

王安石诗词源自同一项目的《全宋诗》JSON（`全唐诗/poet.song.31000.json`、`32000`、`33000`），原句顺序及篇名保留；《六年》与《和惠思韵二首·蝉》参照[识典古籍《临川先生文集》](https://www.shidianguji.com/book/SBCK203/chapter/SBCK203_1230)和[维基文库《王临川集》](https://zh.wikisource.org/zh-hans/和惠思韻二首·蟬)的文本。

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
- 诗词库或发牌规则更新后挑战码版本变更为 FH12，旧版本挑战码不兼容。
- 暂无云端排行榜，战报可手动分享。

V2.5 曾通过 6,900 组发牌模拟。V2.6 验证王安石和混合题库在三档难度、100 个种子下的 600 组抽样：组数、同局句子去重和随机种子确定性均通过；发牌逻辑未改动，未重跑完整清台模拟或手机实测。

V2.7 另完成 600 组王安石及混合题库抽样测试（三档难度各 100 个种子），检查组数、同局诗句去重和确定性；未重跑完整清台模拟或手机实测。新增文本沿用《全宋诗》及 OpenCC 转换，未逐字校勘。

## V2.8 山谷、香山与汉魏六朝

- 黄庭坚 551 组（新增 480），包含《冲雪宿新寨忽忽不乐》两联；倾向山水、怀人、幽默、闲适。
- 白居易 553 组（新增 420），偏向悼念、思友、爱情、离别、衰老。
- 汉魏六朝总集 1415 组；新增七个专场：汉乐府 160、古诗十九首 123、建安风骨 250、魏晋诗 260、南朝乐府 200、北朝民歌 83、南北朝文人诗 340 组。专场允许交集，混合题库按诗句配对去重。
- 黄庭坚、白居易取自 chinese-poetry/chinese-poetry 宋诗 55000–58000、唐诗 21000–24000 JSON；汉魏六朝取自 [Werneror/Poetry](https://github.com/Werneror/Poetry)（MIT）的汉、魏晋、南北朝 CSV，北朝民歌补充[《乐府诗集》卷二十五](https://www.shidianguji.com/book/SBCK309/chapter/SBCK309_207)及《敕勒歌》。按作者、篇名、传统歌辞名称归类，自动筛选优先情感、意象，未逐句校勘，可能有异文和题署争议。
- V2.8 3300 组抽样验证通过（三档难度、100 随机种子、11 个更新专场）；未重跑完整清台模拟或手机实测。

Werneror/Poetry 原始许可声明：

```text
MIT License

Copyright (c) 2018 Werner

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```


## V2.9 香山与花间

- 白居易：828 组（本轮新增 275 组，选自 35 篇作品），侧重琴乐、闲居、山水、怀人、亲情与岁月感怀；本轮不新增讽谕及时政题材。专场入口保留“香山居士”称号，不使用“多情”等标签。
- 花间词：1069 组（本轮新增 1018 组）。以《花间集》十卷数据为基础，源数据共 497 首、18 位词人；本轮新增句组覆盖其中 381 首作品。按原始段落拆分相邻词句，只收录恰好由两句组成的段落，不跨段拼接。
- 混合题库：9484 组不重复配对。本轮新增句组已并入混合题库；挑战码版本更新为 FH12。
- 抽样检查：白居易、花间词和混合题库各进行 300 次随机抽取，均能抽满 18 组且同局诗句不重复；未重跑完整清台模拟或手机实测。

《花间集》源数据来自 [chinese-poetry/chinese-poetry](https://github.com/chinese-poetry/chinese-poetry) 项目“五代诗词/huajianji”十卷 JSON，包含温庭筠、韦庄、皇甫松、薛昭蕴、牛峤、张泌、毛文锡、牛希济、欧阳炯、和凝、顾敻、孙光宪、魏承班、鹿虔扆、阎选、尹鹗、毛熙震、李珣等 18 位词人。繁体转简体沿用 OpenCC 的 TSCharacters 与 TSPhrases 词表。词句按原始段落拆分，不跨段拼接；源数据可能存在异文，题库属于可玩性选录，非校勘本。

## V2.10 醉翁诗词

- 新增欧阳修专场：102 组，选自 32 篇诗词，包含颍州西湖《采桑子》《踏莎行·候馆梅残》《画眉鸟》《梦中作》等。选录相邻句，略去牌面标点，个别字采用通行简体写法；非全集或校勘本。
- 古籍文本参考维基文库所载[《六一词》](https://zh.wikisource.org/zh-hans/六一詞)与《欧阳修集》[卷十一](https://zh.wikisource.org/zh-hans/歐陽修集/卷011)、[卷十二](https://zh.wikisource.org/zh-hans/歐陽修集/卷012)、[卷五十二](https://zh.wikisource.org/zh-hans/歐陽修集/卷052)。
- 新增句组只进入独立专场，FH12 与旧专场（包括群贤雅集）的抽牌逻辑和题库保持不变。模拟验证新专场 1,200 局的确定性、句子去重及清台路径，另比对旧专场 1,440 局的牌序。
