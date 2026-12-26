# JLPT N1–N5 词汇牌组【简／繁】【语音＆例句＆配图】

<p align="center">
  <a href="https://github.com/amemiya02/anki-jlpt-decks/releases/latest"><img src="https://img.shields.io/github/v/release/amemiya02/anki-jlpt-decks?style=for-the-badge&amp;label=Release&amp;labelColor=0b3d91&amp;color=2e6ce6&amp;logo=anki&amp;logoColor=white" alt="最新版本" /></a>
  <a href="#license"><img src="https://img.shields.io/badge/License-CC%20BY--NC%204.0-7FC0AD?style=for-the-badge" alt="License: CC BY-NC 4.0" /></a>
</p>

## 前言

这是一个 Anki 日语词汇牌组，收录 JLPT N1–N5 共 11,728 个词条，包含释义、例句、单词与例句音频，部分词条配有图片，支持[简繁中文](#使用繁體中文)切换。

本牌组基于 **egg rolls** 的 [eggrolls-JLPT10k-v4](https://github.com/5mdld/anki-jlpt-decks)（v26.12.22）修改而来，在原牌组上修订了释义与例句，补充了真题词汇，并加入配图和真题出处。详见[来源与致谢](#来源与致谢)。

本牌组**免费**发布，仅供个人学习，请勿购买任何付费版本。

![卡片预览：正面、带剧照的背面、带照片的背面](./images/preview.png)

## 目录

- [前言](#前言)
- [牌组内容](#牌组内容)
- [下载与安装](#下载与安装)
- [推荐设置](#推荐设置)
- [更新牌组](#更新牌组)
- [常见问题](#常见问题)
- [高级选项](#高级选项)
- [反馈](#反馈)
- [来源与致谢](#来源与致谢)
- [License](#license)

## 牌组内容

### 范围与分类

| 级别 | 词条 | 高频 | 中频 | 低频 | 带图 |
| ---- | ---: | ---: | ---: | ---: | ---: |
| N5 | 803 | – | – | – | 121 |
| N4 | 764 | – | – | – | 113 |
| N3 | 1,987 | 386 | 716 | 885 | 534 |
| N2 | 4,175 | 853 | 1,539 | 1,783 | 756 |
| N1 | 3,999 | 466 | 1,211 | 2,322 | 423 |

N3–N1 按在该级别真题中出现的场次分级（同一场多次出现只计 1 次）：

| 分类 | 含义 |
| ---- | ---- |
| 高频 | N1：4 场及以上；N2：5 场及以上；N3：8 场及以上 |
| 中频 | N1：2–3 场；N2：2–4 场；N3：3–7 场 |
| 低频 | N1：1 场及以下；N2：1 场及以下；N3：2 场及以下 |

统计范围为 2010 年改制后的 112 场真题，其中 N1–N3 截至 2026 年 12 月。分级仅供参考，JLPT 官方不公布出题范围。

### 与原牌组的区别

- **修订**　修正 1,226 个词条的释义、译文、词性、关联词或例句。
- **补词**　新增 673 个真题中出现过的词条，主要为 N2 和 N1；另为 125 个没有例句的词条补上例句。
- **配图**　1,947 个词条配有图片：动画剧照 1,289 个，附日语场景句、译文和朗读；实物照片 658 个。
- **真题出处**　卡片背面底部标出该词考过的场次与题型，以及在各级别出现的场次。

### 卡片模板

卡片支持浅色和深色模式，字号与间距会随卡片宽度调整。

- **日 → 中（默认）**　看日语单词和例句，回忆中文释义。
- **中 → 日（可选）**　看中文释义，结合例句填空回忆日语单词。详见[开启中日卡片](#开启中日卡片)。

### 卡片标记说明

| 标记 | 含义 |
| --- | --- |
| `N3` `高频` | JLPT 等级与真题出现频率 |
| `真题补充` | 原牌组没有、本牌组新增的词条 |
| `カタカナ語` / `オノマトペ` / `慣用句` / `敬語` | 片假名词汇 / 拟声拟态词 / 惯用句 / 敬语 |
| `②` / `①+②` | 单词音调（`+` 表示复合词音调） |
| `他動1` / `名②・副⓪` | 词性。数字 `1`、`2`、`3` 分别表示五段、一段、カ变或サ变动词；词性后附数字表示该词性对应的音调 |
| `真题` | 考过的场次与题型，以及出现场次 |
| 橙色下划线 | 当前单词，变形时通常只标出词干 |
| 绿色 / 靛蓝色 | 同义词或关联词 / 反义词 |
| 蓝色喇叭 | 播放录音 |
| 放大镜 | 点击查词 |

### 标签

- `真题::N2::2025-12`：该场考过的词，可用 `tag:真题::N2::2025-12` 搜索或创建筛选牌组。
- `JLPT词汇::真题补充`：新增词条。
- `勘误`：相对原牌组有修订的词条。

## 下载与安装

> [!IMPORTANT]
> 请使用官方最新版 Anki / AnkiMobile / AnkiDroid，不保证兼容旧版或其他类 Anki 应用。

1. 安装官方 Anki：

   - Windows / macOS / Linux：[Anki 官网](https://apps.ankiweb.net/)
   - iOS / iPadOS：[AnkiMobile Flashcards](https://apps.apple.com/app/ankimobile-flashcards/id373493387)
   - Android：[Play Store](https://play.google.com/store/apps/details?id=com.ichi2.anki) ｜ [GitHub Releases](https://github.com/ankidroid/Anki-Android/releases/latest)

2. 前往 [Releases 页面](https://github.com/amemiya02/anki-jlpt-decks/releases/latest)下载最新版牌组 `JLPT-Vocab.apkg`（约 440 MB，包含 N5–N1 全部词条）。

3. 用 Anki 导入 `.apkg` 文件。首次导入建议勾选「导入所有牌组预设配置」。导入后总牌组为「JLPT词汇」，N5–N1 各为一个子牌组，可以只学需要的级别。

4. [注册](https://ankiweb.net/account/signup)并[登录 AnkiWeb 账号](https://ankiweb.net/account/login)，即可在多台设备之间同步学习进度。首次同步请等媒体文件上传完成后，再同步其他设备。

本牌组与原版 eggrolls 牌组互相独立，可以同时安装，但原版的学习进度不会带过来。

## 推荐设置

- **每日上限**　自带预设为每天 20 张新卡。如果当天的复习经常做不完，先减少新卡量。
- **FSRS**　建议在牌组选项中开启。
- **音频**　保持「不自动播放音频」为勾选状态，翻面时模板会自动播放单词。其他方式见[音频播放](#音频播放)。
- **学习顺序**　点进要考的级别学习即可，不必从 N5 开始；时间有限时，先学「高频」，再学「中频」。

Anki 官方手册：[简体中文](https://open-spaced-repetition.github.io/anki-manual-zh-CN/intro.html) ｜ [English](https://docs.ankiweb.net/)

## 更新牌组

> [!WARNING]
> 更新前请先备份整个 Anki 集合。导入更新会覆盖本地对内容、标签和模板的修改。

下载最新版 `.apkg` 文件并再次导入即可，不会影响学习进度。导入选项建议：

- 「导入所有学习进度信息」：关闭
- 「导入所有牌组预设配置」：关闭
- 「合并笔记模板」：打开
- 「更新笔记」：仅在笔记较现有新时
- 「更新笔记模板」：仅在笔记较现有新时

「更新笔记」选「始终」会覆盖你自己加的标签和改动。

## 常见问题

<details>
<summary>卡片没有样式，正面直接显示出答案怎么办？</summary>
<p>26.12.25 版的笔记模板编号与另一套德语牌组重复，合并导入时样式会被覆盖。按以下步骤恢复，学习进度不受影响：</p>
<ol>
<li>备份：导出整个集合（<code>.colpkg</code>，包含学习进度）。</li>
<li>下载最新版，按上面「更新牌组」的选项导入。「合并笔记模板」第一次导入就要打开；先关着导入、再打开重来，可能报错或打乱词条。</li>
<li>确认本牌组的样式已恢复后，打开德语牌组的笔记模板，删除残留的「日中」「中日」两个卡片类型。如果提示会删除一万张以上的卡片，说明第 2 步没有成功，请取消。</li>
</ol>
</details>

<details>
<summary>同步后无法播放录音，或图片、字体不显示怎么办？</summary>
<p>媒体文件与学习进度分开同步，首次同步可能需要数十分钟。请先在导入端等媒体上传完成，再同步其他设备。</p>
</details>

<details>
<summary>AnkiDroid 导入很慢怎么办？</summary>
<p>导入大量媒体文件时可能较慢。可先在桌面端导入，再同步到 AnkiDroid。</p>
</details>

<details>
<summary>为什么单词会自动播放两遍？</summary>
<p>请在牌组选项中勾选「不自动播放音频」，避免 Anki 和模板同时播放。</p>
</details>

<details>
<summary>为什么有些单词听起来和假名不一样？</summary>
<p>例如「だいがく」中的「が」听起来像「な」，通常与<a href="https://zh.wikipedia.org/wiki/%E9%BC%BB%E6%BF%81%E9%9F%B3">鼻濁音</a>和<a href="https://spot-pj.com/glossary/no28-vowel-devoicing/">母音の無声化</a>有关，不一定是错误。</p>
</details>

<details>
<summary>为什么只有部分单词在正面标注假名？</summary>
<p>主要为常用漢字表范围外的汉字或读音标注假名。若想隐藏正面注音，将 <code>--cfg-display</code> 设为 <code>'kanji'</code>。</p>
</details>

<details>
<summary>macOS 点放大镜显示「未找到结果」怎么办？</summary>
<p>请在「词典」App 的设置中勾选日语相关词库，或将 <code>--cfg-dict-mac</code> 改为 <code>'mazii'</code>。</p>
</details>

## 高级选项

以下选项都在卡片模板「样式（CSS）」的顶部修改，两个方向共用。桌面端路径：浏览 → 选中本牌组的一张卡片 → 卡片… → 样式。

### 卡片显示设置

| 功能 | CSS 参数 | 默认值 | 其他选项 |
| --- | --- | --- | --- |
| 中文显示 | `--cfg-lang` | `'zh-Hans'` 简体 | `'zh-Hant'` 繁体 |
| 「日-中」正面词头 | `--cfg-display` | `'default'` 原词及注音（如有） | `'kana'` 仅假名，`'kanji'` 仅汉字 |
| 「日-中」正面音调 | `--cfg-front-pitch` | `false` 仅背面显示 | `true` 正面也显示 |
| 正面例句区 | `--cfg-front-examples` | `'examples'` 仅例句 | `'none'` 隐藏，`'all'` 加上关联词和反义词 |
| 背面例句注音 | `--cfg-back-ruby` | `true` 显示 | `false` 隐藏 |
| 卡片最大宽度 | `--cfg-max-width` | `620px` | `none` 不限宽 |

### 使用繁體中文

```css
--cfg-lang: 'zh-Hant';
```

### 修改查词词典

在对应平台的 `--cfg-dict-*` 参数中填写词典预设名，或填入含 `{query}` 的自定义链接：

```css
--cfg-dict-win: 'weblio';
--cfg-dict-android: 'https://example.com/?q={query}';
```

可用的预设名（Mazii、Weblio、Kotobank、Jisho、MOJi、欧路、物書堂等）见样式顶部的注释。

### 音频播放

| 翻面后的播放方式 | 勾选「不自动播放音频」 | `--cfg-playback` |
| --- | --- | --- |
| 仅自动播放单词（默认） | 是 | `'force'` |
| 自动播放单词和例句 | 否 | `'default'` |
| 全部手动播放 | 是 | `'default'` |

### 开启中日卡片

「中-日」卡片默认关闭。

- **全部开启**　打开卡片模板，选择「中-日」，在**正面模板**第 4 行将 `{{#Alt2}}` 改为 `{{^Alt2}}` 并保存。
- **只开启个别词**　在该笔记的 `Alt2` 字段填入任意字符。

如需暂停，在「浏览」中暂停这些卡片即可。**清理空卡片会同时删除对应的学习记录。**

## 反馈

发现错误请提交 [GitHub Issues](https://github.com/amemiya02/anki-jlpt-decks/issues)，请附上单词和级别。本牌组的问题请勿反馈给原作者。

## 来源与致谢

- **原牌组**　词条、释义、例句、录音与卡片模板来自 **egg rolls** 的 [eggrolls-JLPT10k-v4](https://github.com/5mdld/anki-jlpt-decks)（v26.12.22，[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)）。本牌组对内容和模板均有修改，与原作者无关。
- **真题出处**　主要依据 [astraJLPT-Editorial](https://github.com/astraJLPT/astraJLPT-Editorial) 整理。牌组只标注场次与题型，不收录真题原文。
- **动画剧照**　来自[吉卜力工作室官网](https://www.ghibli.jp/works/)公开的作品静止画，版权归各权利人所有，权利标注见卡片。剧照下的日语句子是对画面的描述，不是影片台词。
- **照片**　来自 [Wikimedia Commons](https://commons.wikimedia.org/)，作者、授权与原始链接见 [image-credits.csv](./image-credits.csv)。
- **新增词条的音调**　参考 [Kanjium](https://github.com/mifunetoshiro/kanjium)（[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）。
- **新增内容的录音**　为微软 `ja-JP-NanamiNeural` 合成语音。

感谢 egg rolls 及原牌组的所有贡献者。

## License

本牌组沿用原牌组的 [CC BY-NC 4.0](./LICENSE) 协议。使用、修改或分享时，需遵守以下条件：

1. 署名：注明原作者 **egg rolls** 和原牌组链接 `https://github.com/5mdld/anki-jlpt-decks`，并说明是否修改过内容。
2. 非商业性使用：不得将本牌组用于商业目的，包括直接售卖或整合进付费产品。
3. 无附加限制：不得添加额外条款或技术措施，限制他人行使本协议允许的权利。

以上协议**不包括图片**：动画剧照版权归原权利人所有，照片按各自的授权使用，见 [image-credits.csv](./image-credits.csv)。

牌组内嵌的子集化字体 [Klee One](https://github.com/fontworks-fonts/Klee) 与[思源宋体](https://github.com/adobe-fonts/source-han-serif)遵循 [SIL Open Font License 1.1](./OFL.txt)。
