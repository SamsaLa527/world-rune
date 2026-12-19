# 世界观符 · 一图多参

**把一句创意变成一张 AI 视频设定板，再配一份能直接试拍的提示词。**  
SamsaLa AIGC 频道 · Codex Skill · MIT

[下载全部原图、提示词和 Skill](https://github.com/SamsaLa527/world-rune/archive/refs/heads/main.zip)　·　[中文使用指南](GUIDE.md)　·　[查看 Skill](world-rune/SKILL.md)

> 一只会倒带的柴犬，怎么在主人进门前救回被它拆了的客厅？

[![《倒带吧，柴柴！》世界观符。按下项圈上的表，只有目标物倒带，柴犬照常行动。](examples/shiba/board.png)](examples/shiba/board.png)

留意图里的五个字 **「只倒放目标」**。羽毛得飞回抱枕里，柴犬还得接着演。把这条规则画出来，再在视频提示词里写清楚谁动、什么时候动，模型就有了具体的画面参考。

我把设计这张图的过程做成了 `world-rune`。输入一个故事、剧本或产品简报，Skill 会写出**设定板生图提示词**和**配套图生视频提示词**。有生图工具时，也可以直接让它画出设定板。

## 三组案例，打开就能试

**不装 Skill 也能用。** 选一行，下载 PNG 原图，复制同一行的图生视频提示词，在你使用的视频工具里上传图片、粘贴提示词，设好片长和画幅。想重新画一张，就从生图提示词开始。

| 题材 | 目标成片 | 原图与提示词 |
| --- | --- | --- |
| 动画 · 倒带吧，柴柴！ | 15 秒 · 横版 16:9 | [原图](examples/shiba/board.png)　[生图](examples/shiba/image.txt)　[图生视频](examples/shiba/video.txt) |
| 广告 · 让光跟上 | 15 秒 · 横版 16:9 | [原图](examples/sneakers/board.png)　[生图](examples/sneakers/image.txt)　[图生视频](examples/sneakers/video.txt) |
| 古装短剧 · 大人，嚼一下 | 30 秒 · 竖版 9:16 | [原图](examples/crackers/board.png)　[生图](examples/crackers/image.txt)　[图生视频](examples/crackers/video.txt)　[补拍剧照](examples/crackers/stills.txt) |

三张设定板原图均为 **1920 × 1080 PNG**。短剧用横版图规划竖屏成片，上传时请留意裁切。[竖屏处理方法](GUIDE.md#竖屏短剧怎么用横版图)

### 跑鞋广告《让光跟上》

「科技感」怎么拍？先听见落脚声，身后的灯再慢半拍亮起。鞋本身不发光。试拍时，盯着跑者前方还没亮的灯看。

[![银白跑鞋，跑者向右，灯光沿身后依次点亮](examples/sneakers/board.png)](examples/sneakers/board.png)

### 古装短剧《大人，嚼一下》

县令偷吃了锅巴，怎么让他露馅？摊主只说了一句「大人，您嚼一下」。配乐停半拍，让那声「咔嚓」既揭穿县令，也让人听出锅巴有多脆。

[![县令偷吃锅巴，在公堂上被一声脆响揭穿](examples/crackers/board.png)](examples/crackers/board.png)

## 换成你的故事

按[安装步骤](GUIDE.md#安装到-codex)把 [world-rune 文件夹](world-rune/)装进 Codex，然后试试这句话。

```text
$world-rune 一只柴犬能让选中的东西倒带。主人还有 15 秒到家，它刚把抱枕撕了。
做一张横版动画世界观符，给我生图提示词和配套的视频提示词。
```

想看从一句话到成图，再根据成图修正视频词的完整过程，可以读内置示例 [《借风送月》](world-rune/references/example.md)。

## 灵感与许可

「世界观符」和「一图多参」的创作思路受到**多参宗冰皓老师《布丁急救》**的启发。感谢原作者的分享。这里公开的是 SamsaLa 整理的 Skill、配套指南和使用 AI 制作的示例，未收录原作者的作品画面。

本仓库的 Skill、示例原图、提示词和文档统一采用 [MIT 许可](LICENSE)。复制或分发全部或实质性部分时，请保留版权声明和许可声明。

欢迎在 [Issues](https://github.com/SamsaLa527/world-rune/issues) 分享你的试拍。哪条规则最难让模型执行？附上你的输入、预期和实际画面，方便大家一起改进。
