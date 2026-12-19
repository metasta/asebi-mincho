# Asebi Mincho / 馬酔木明朝

[日本語](README.md)

Asebi Mincho is a Japanese serif typeface for setting text in traditional kanji forms.

[Try the font (Japanese)](https://metasta.github.io/back-in-type-continued/asebi-mincho/) · [Download](https://github.com/metasta/asebi-mincho/releases)

![Horizontal text from Ten Nights of Dreams and vertical text from Tangled Hair, both with ruby readings](asebi-specimen.png)

Horizontal text from [Natsume Sōseki’s *Ten Nights of Dreams*, First Night](https://www.aozora.gr.jp/cards/000148/files/799_14972.html)<br>
Vertical text from [Yosano Akiko’s *Tangled Hair*](https://www.aozora.gr.jp/cards/000885/files/51307_47033.html)

Type the modern forms 静 and 写 to display the traditional forms 靜 and 寫.

## Installation

Extract the release ZIP and install `AsebiMincho2-Light.otf`. In your application’s font menu, select **Asebi Mincho 2** or **馬酔木明朝 2**. You can keep version 1 installed alongside version 2.

The weight is Light. The PostScript name is `AsebiMincho2-Light`.

## About the typeface

### Character coverage

**Kanji**<br>
Asebi Mincho covers 12,103 kanji, including all four levels of JIS X 0213, Unicode compatibility ideographs, and kanji identified in Aozora Bunko’s annotations for characters outside JIS X 0208.

**Other characters**<br>
The font covers rows 1–8 of JIS X 0208, including kana, Latin letters, digits, Greek, Cyrillic, punctuation, and box-drawing characters. It also includes halfwidth katakana, 16 marks for reading Classical Chinese in Japanese, and ligatures for the Japanese era names from Meiji through Reiwa.

[Character coverage (Japanese)](docs/coverage.md)

### Glyph sources

Most kanji glyphs come from [I.Ming Seiji](https://github.com/epistularum/kanji-restoration/releases/tag/v1.1). Its selection criteria take into account pronunciation, meaning, and the relationships between variant forms, as documented in dictionaries such as the *Dai Kan-Wa Jiten* (大漢和辞典), *Hanyu Da Zidian* (漢語大字典), and *Dictionary of Chinese Character Variants* (異體字字典).

Asebi Mincho includes some kanji that I.Ming Seiji does not cover. For others, the [selection records](https://github.com/epistularum/kanji-restoration/blob/v1.1/seiji.tsv) do not show whether the character was checked against dictionaries. In both cases, glyph selection for Asebi Mincho followed the same [criteria](https://github.com/epistularum/kanji-restoration/blob/v1.1/README.md#正字-criteria), drawing on dictionaries and examples of usage.

Most kana, alphabetic characters, punctuation, and symbols come from Nishiki Mincho. Additions and revisions include the wavy dash and horizontal forms of the *ku-no-ji-ten* (くの字点), a kana repetition mark.

#### Source fonts

| Font | Glyphs used in Asebi Mincho |
| --- | --- |
| [I.Ming Seiji v1.1](https://github.com/epistularum/kanji-restoration/releases/tag/v1.1) | Kanji and symbols containing kanji, such as ㊫ and ㋿. |
| [I.Ming 8.10](https://github.com/ichitenfont/I.Ming/tree/master/8.10) | The form of 亘 with 日 in the center, also used for 𠄢 and 𠄢. |
| [I.MingVar 8.10](https://github.com/ichitenfont/I.Ming/tree/master/8.10) | 罺, 𦌾, 䍙, and their corresponding compatibility ideographs. |
| [Nishiki Mincho](https://www.akenotsuki.com/eyeben/fonts/nishiki.html) 1.111 | Kana, alphabetic characters, punctuation, and symbols. |
| [Sanban Mincho 1.001](https://www.akenotsuki.com/eyeben/fonts/sammin.html) | Halfwidth katakana, halfwidth punctuation, and radical symbols such as ⺅. |
| [IPAmj Mincho 006.01](https://moji.or.jp/mojikiban/font/) | 㦣 and other forms, including 予 and 余 for use alongside 豫 and 餘. |

[Glyph sources (Japanese)](docs/sources.md)

## Changes from version 1

### A new basis for selecting traditional forms

[Version 1](https://metasta.github.io/asebi/) used the older forms (*kyūjitai*, 旧字体) listed in Kadokawa’s *Shinjigen* dictionary. Version 2 follows I.Ming Seiji in selecting forms (*seiji*, 正字) based on the origins of the characters.

This change also removed some decorative details of traditional Mincho type. In each pair below, the version 1 glyph (left) has a small projection at the start of the right-falling stroke. The version 2 glyph (right) omits it.

<img src="docs/asebi-editions.png" width="600" alt="In 文 and 校, the small projection at the start of the right-falling stroke appears in version 1 and is absent in version 2.">

### Two features for distinguishing kanji that share a modern form

- **[Contextual alternates (calt)](docs/contextual-forms.md)**<br>
  The displayed form depends on the surrounding characters. For example, with this feature enabled, 弁別 appears as 辨別 and 花弁 as 花瓣.
- **[Ideographic variation sequences (IVS)](docs/ivs.md)**<br>
  You can specify the form you want. For example, when 余 means “I,” you can preserve that form in place of the default 餘.

## License

Asebi Mincho is distributed under the [IPA Font License Agreement v1.0](IPA_Font_License_Agreement_v1.0.txt). The release ZIP includes copyright notices for the source fonts, instructions for restoring the original fonts, and OpenType tables in TTX format for editing.

## Technical documentation

These documents are in Japanese.

- [Character coverage](docs/coverage.md)
- [Glyph sources](docs/sources.md)
- [Kanji glyph selection and review records](docs/glyph-differences.md)
- [Contextual alternates (calt)](docs/contextual-forms.md) · [Contextual rules and examples](docs/context-dictionary.md)
- [Ideographic variation sequences (IVS)](docs/ivs.md)
- [Usage notes and known issues](docs/known-issues.md)

## Feedback

Questions, suggestions, and bug reports are welcome on [GitHub Issues](https://github.com/metasta/asebi-mincho/issues).
