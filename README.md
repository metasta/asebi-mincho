# 馬酔木明朝 / Asebi Mincho

[English](README.en.md)

馬酔木（あせび）明朝は、日本語を正字で組むための明朝体です。

[試し書き](https://metasta.github.io/back-in-type-continued/asebi-mincho/) · [ダウンロード](https://github.com/metasta/asebi-mincho/releases)

![馬酔木明朝で組んだ『夢十夜』の横組みと『みだれ髪』の縦組み。ともに総ルビ。](asebi-specimen.png)

横組み　[夏目漱石『夢十夜』第一夜](https://www.aozora.gr.jp/cards/000148/files/799_14972.html)<br>
縦組み　[与謝野晶子『みだれ髪』](https://www.aozora.gr.jp/cards/000885/files/51307_47033.html)

入力する文字は新字のままで、「靜」や「寫」などの字形を表示します。

## 利用方法

配布ZIPを展開し、`AsebiMincho2-Light.otf` をインストールします。アプリのフォント一覧で「馬酔木明朝 2」または「Asebi Mincho 2」を選びます。旧版と併用できます。

ウェイトは Light、PostScript名は `AsebiMincho2-Light` です。

## 特色

### 収録範囲

**漢字**<br>
JIS X 0213 の第1〜第4水準の漢字をすべて収録します。Unicodeの互換漢字や、青空文庫の外字注記から集めた漢字なども含め、計12,103字です。

**漢字以外**<br>
かな、英数字、ギリシャ文字、キリル文字、約物、罫線など、JIS X 0208 の1〜8区をすべて収録します。このほか、半角カタカナ、漢文訓読用記号16字、明治から令和までの元号の合字なども収録します。

[文字の収録範囲](docs/coverage.md)

### 字形の由来

漢字の大半には[一点明朝正字](https://github.com/epistularum/kanji-restoration/releases/tag/v1.1)の字形を採用しました。一点明朝正字は『大漢和辞典』『漢語大字典』『異體字字典』などの字書を照合し、字の音、意味、異体字の関係に基づいて字形を選定した正字フォントです。一点明朝正字にない字や、[選定表](https://github.com/epistularum/kanji-restoration/blob/v1.1/seiji.tsv)からは字書との照合を確認できない字については、独自に字書や用例を調べ、同じ[字形選定基準](https://github.com/epistularum/kanji-restoration/blob/v1.1/README.md#正字-criteria)に基づいて字形を定めました。

かな・欧文・約物・記号の大半には錦明朝を採用しました。また、波ダッシュや横組み用の「くの字点」など、一部の字を追加・変更しました。

#### 素材としたフォント

| フォント名 | 採用した字形 |
| --- | --- |
| [一点明朝正字 v1.1](https://github.com/epistularum/kanji-restoration/releases/tag/v1.1) | 漢字と、漢字を含む「㊫」「㋿」などの記号。 |
| [一点明朝 8.10](https://github.com/ichitenfont/I.Ming/tree/master/8.10) | 中央に「日」を置く「亘」の字形。「𠄢」「𠄢」も同じ字形です。 |
| [I.MingVar 8.10](https://github.com/ichitenfont/I.Ming/tree/master/8.10) | 「罺」「𦌾」「䍙」と、対応する互換漢字。 |
| [錦明朝](https://www.akenotsuki.com/eyeben/fonts/nishiki.html) 1.111 | かな・欧文・約物・記号。 |
| [三番明朝 1.001](https://www.akenotsuki.com/eyeben/fonts/sammin.html) | 半角カタカナ・半角約物・部首記号「⺅」など。 |
| [IPAmj明朝 006.01](https://moji.or.jp/mojikiban/font/) | 「豫」「餘」と書き分けるための「予」「余」や、「㦣」など。 |

[字形の由来](docs/sources.md)

## 旧版（1系）からの変更点

### 「旧字明朝」から「正字明朝」へ

[旧版](https://metasta.github.io/asebi/)は『角川 新字源』を基準とする「旧字明朝」でした。新版では漢字の字形を一点明朝正字に準じて選び、字の成り立ちに基づく「正字明朝」としました。

基準の変更により、明朝体活字の伝統的な装飾筆画を省きました。「文」「校」で右下に伸びる画の始めにあった小さな飾り（ツメ）がその一例です。

<img src="docs/asebi-editions.png" width="600" alt="旧版と新版の「文」「校」。旧版には右下に伸びる画の始めに左下に突き出すツメがあり、新版にはありません。">

### 正字の組版を助ける二つの機能

- **[文脈による字形選択（calt）](docs/contextual-forms.md)**<br>
  フォントが前後の文字に応じて、適切な正字の形を自動で選びます。
- **[異体字シーケンスによる字形指定（IVS）](docs/ivs.md)**<br>
  書き手は、通常なら別の正字で表示される漢字でも、入力した字そのものの形を指定できます。

## 使用許諾

馬酔木明朝は[IPAフォントライセンス v1.0](IPA_Font_License_Agreement_v1.0.txt)で配布します。配布ZIPには、各素材の著作権表示、原版に戻す手順、再加工用のOpenTypeテーブル（TTX）が含まれます。

## 技術資料

- [文字の収録範囲](docs/coverage.md)
- [字形の由来](docs/sources.md)
- [漢字の字形選定と照合記録](docs/glyph-differences.md)
- [文脈による字形選択（calt）](docs/contextual-forms.md)・[文脈辞書](docs/context-dictionary.md)
- [異体字シーケンスによる字形指定（IVS）](docs/ivs.md)
- [利用上の注意と既知の不具合](docs/known-issues.md)

## ご意見・ご質問

ご意見やご質問、不具合のご報告は、[GitHub Issues](https://github.com/metasta/asebi-mincho/issues) にお気軽にお寄せください。
