# From Middle Chinese · 中古为底看现代汉语

Learning modern Chinese dialects through their sound correspondences with Middle Chinese.

[大陆简体](README.zh-CN.md) · [臺灣正體](README.zh-TW.md) · [香港繁體](README.zh-HK.md) · **English**

**→ [常用字读音对照：从普通话看各地方言](https://mashiyuan67.github.io/from-middle-chinese/everyday-characters-mandarin-to-dialects.html)** (Everyday character readings: from Mandarin to the dialects. The page is in Chinese.)

[![Screenshot of the everyday character readings page](images/everyday-characters-mandarin-to-dialects.png)](https://mashiyuan67.github.io/from-middle-chinese/everyday-characters-mandarin-to-dialects.html)

## Why I made this

I started this project to learn and understand different Chinese dialects for myself. I belong to a generation that grew up speaking a dialect, and I watched my hometown dialect fade away for good. That felt like a loss, and it also made me more interested in dialects. On a longer timescale, languages splitting, mixing and replacing one another is something that has happened again and again in history. The decline of today's dialects rolls on. We can hardly change it, and perhaps need not try. That does not stop us from recording and understanding them. The way a sound system shifts across time and place carries a diversity that is in harmony without being uniform. The change itself reflects some underlying structure of human thought, and has a beauty of its own. In the age of artificial intelligence, this kind of recording and attention may also leave unexpected echoes.

Looking beyond Chinese, since modern nation-states formed, non-standard languages around the world have been disappearing fast. A century or two ago, northern France spoke various langues d'oïl and the south spoke Occitan. The French we learn today is only the Paris-area form of the oïl varieties, and the others have nearly died out. Japan modernized from the Meiji era on and promoted a standard language. Local dialects on the main islands quickly converged toward it, and the Ryukyuan languages of Okinawa are endangered.

Chinese dialects are also declining sharply under the impact of modern society, but for certain reasons the Chinese dialects that survive are still relatively rich. Chinese characters also offer a convenient and interesting angle. The same character, however it is read in Mandarin, Hokkien or Cantonese, can be matched character by character, and most of these correspondences are regular. With characters as an index, these regularities can be traced back many centuries.

## Why Middle Chinese

Middle Chinese roughly means Chinese from the Northern and Southern dynasties to the Tang and Song. From the Wei and Jin dynasties on, China had rhyme books, which grouped together characters that were pronounced the same. Each group is one sound (音韵地位, its phonological position). The earliest surviving one is the *Qieyun* of the Sui dynasty. The *Guangyun* of the Northern Song expanded it. Both record the standard reading pronunciation accepted by the literati around the Sui and Tang. What is usually called Middle Chinese is this sound system.

Characters that were homophones in Middle Chinese are mostly still homophones today. Characters that are homophones today were often distinct in Middle Chinese. So Middle Chinese makes finer distinctions than the modern dialects, and can serve as a basic framework for understanding the dialects of today.

This does not mean that every modern dialect descends strictly from Middle Chinese. Min, for example, may keep some distinctions older than the *Qieyun*. Here Middle Chinese is only a common reference. It gives the characters a first rough classification, which is more systematic and more convenient than looking at them one by one.

## Currently available

### [常用字读音对照：从普通话看各地方言](https://mashiyuan67.github.io/from-middle-chinese/everyday-characters-mandarin-to-dialects.html)

*Everyday character readings: from Mandarin to the dialects (in Chinese)*

This page lines up the readings of frequently used characters in Mandarin and in different dialects of the modern Chinese language family (Hokkien, Hakka, Cantonese, etc.), and draws them as a chart. People who speak two dialects can often sense that the readings on the two sides correspond. Characters with a certain final on one side are often read, as a batch, with another final on the other side, and initials or whole syllables often behave the same way. The page turns this sense into concrete, visual charts and statistics, so you can see at a glance which readings correspond in batches and which characters are exceptions. No background in linguistics is needed. Dialect readings are written in IPA, but you don't have to know IPA. The characters inside each circle tell you what the sound is in your dialect.

- **Characters**: the 3,500 characters of the *List of Frequently Used Characters in Modern Chinese* (现代汉语常用字表), or only its 2,500 most common ones.
- **Dialects**: 49 locations. Mandarin (broad sense) 7, Jin 1, Wu 6, Hui 1, Gan 1, Xiang 2, Min (including Hokkien) 17, Yue (including Cantonese) 7, Pinghua 2, Hakka 5. Four of them are in Bangkok and Malaysia.
- **Comparison**: by initial, final, tone or whole syllable. Any two locations can be compared, and Middle Chinese can be used as a location too.
- **Writing**: Mandarin can be shown in pinyin, zhuyin or IPA. The whole page can switch between four character forms: mainland simplified, OpenCC traditional, Taiwan standard and Hong Kong traditional.

Details of the method and definitions are in the page's 说明 (notes) tab.

<details markdown="1">
<summary>Known issues</summary>

- The "regular" and "exception" labels on the page are computed statistically. They are only a filter. They miss some exceptions, and may mark a few conditioned splits as exceptions.
- Most data-entry errors in the Xiaoxuetang tables are kept as they are, and will be fixed point by point later. Examples found so far: in Jinan the two colloquial readings of 堡 are merged into one entry, in Jieyang the row for 仁 is shifted, in Hong Kong the initial of 衰 is written as a, and in Hefei the characters of the 来 initial read with the final ɿ are all recorded with a zero initial (to be checked against the original source).
- A few characters are attached to the wrong *Guangyun* entry, which makes them look like exceptions. For example, 唇 is attached to 唇 側鄰切, while "lip" should be 脣. 吃 is attached to 吃 居乞切, while "eat" should be 喫.
- How much each location marks literary and colloquial readings varies a lot. Outside Min, few are marked. A few of the removed 俗 ("vulgar") readings are actually colloquial readings, and were removed as well.

</details>

## Planned

- A full version of the comparison, for research
- A tool for entering homophone tables of new dialects

## Sources

Dialect readings come from the Hanzi Gujin Yin database (汉字古今音资料库) of the Department of Chinese Literature, National Taiwan University, and the Institute of Information Science, Academia Sinica, hosted on Xiaoxuetang (小学堂). Middle Chinese phonological positions and reconstructions come from this database and from nk2028's tshet-uinh.

<details markdown="1">
<summary>Full list</summary>

- Hanzi Gujin Yin database: dialect readings, the *Guangyun* character table, and the Middle Chinese reconstructions of Dong Tonghe, Zhou Fagao and Chen Xinxiong (Public Domain Mark).
- nk2028 tshet-uinh-data: phonological positions (CC0).
- nk2028 tshet-uinh derivation schemes and tshet-uinh.js: the reconstructions of Pan Wuyun, Wang Li, Karlgren, unt and msoeg (MIT).
- *List of Frequently Used Characters in Modern Chinese* (1988), text from NightFurySL2001/CJK-character-count (MIT).
- mozillazg/pinyin-data 0.16.0: standard Mandarin readings (MIT).
- Unicode Unihan Database 17.0: simplified and traditional correspondences (Unicode License v3).
- Jun Da's modern Chinese character frequency list: used only to order the characters.
- OpenCC 1.4.2: conversion to traditional, Taiwan and Hong Kong character forms (Apache-2.0).
- d3 v7.9.2 (ISC).
- Fonts: LXGW WenKai Screen, Charis SIL, Source Han Sans TC and Plangothic, all under SIL OFL 1.1. The page embeds renamed subsets.

</details>

## Files

<details markdown="1">
<summary>Files in this repository</summary>

| File | Contents |
| --- | --- |
| `everyday-characters-mandarin-to-dialects.html` | The everyday character readings page |
| `data/xundu_removed.tsv` | Removed 训读 readings, which are readings of another word that borrows this character for writing. One group per row: location, character, phonological position, original Xiaoxuetang reading, note, which reading was removed, how it was identified, whether the character is common |
| `data/su_removed.tsv` | Removed 俗 readings, with the same columns (the second-to-last column is an explanation) |
| `licenses/` | License texts of the third-party data, libraries and fonts |

</details>

## Copyright and license

This repository's own content (the page, the explanatory text and the lists in `data/`) is all rights reserved. Please do not republish or adapt it without permission. Third-party data, libraries and fonts are under their own licenses, see [`licenses/`](licenses/).

## Feedback

If you find an error or have a suggestion, please open an [issue](https://github.com/mashiyuan67/from-middle-chinese/issues).

The page is generated by separate research code, and only the published version is kept here. Claude Code was used for writing the code and preparing the data.
