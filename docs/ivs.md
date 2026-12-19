# 異体字シーケンスによる字形指定（IVS）

馬酔木明朝で「余は」と組むと、通常は「餘は」と表示されます。一人称の「余」をそのままの字形で表示するには、下表の「コピー用」欄から「余」をコピーし、本文に貼り付けます。

「コピー用」欄の「余」は、画面では1字に見えますが、漢字の直後に字形を指定するための文字（異体字セレクタ）が付きます。この漢字と異体字セレクタの組を**異体字シーケンス**（IVS）と呼びます。

## 字形を指定できる17字

馬酔木明朝 2.007 で、漢字を単独で入力した場合（通常）と、異体字セレクタを付けた場合（指定後）の字形を示します。

「芸」だけは、四画の草冠の字形を指定するため、異体字セレクタが **`U+E0102`** です。

| 漢字 | 通常 | 指定後 | コピー用 | セレクタ | 指定後の字形の用例・意味 |
| :---: | :---: | :---: | :---: | :---: | --- |
| 台 | <img src="ivs/53f0.svg" width="56" alt="臺"> | <img src="ivs/53f0-ivs.svg" width="56" alt="台"> | `台󠄀` | `U+E0100` | 三公を表す星の名。相手の手紙を指す「台書」などの敬語にも。 |
| 弁 | <img src="ivs/5f01.svg" width="56" alt="辯"> | <img src="ivs/5f01-ivs.svg" width="56" alt="弁"> | `弁󠄀` | `U+E0100` | 冠。また、「武弁」の弁は武士の意。 |
| 予 | <img src="ivs/4e88.svg" width="56" alt="豫"> | <img src="ivs/4e88-ivs.svg" width="56" alt="予"> | `予󠄀` | `U+E0100` | 一人称の「われ」。また、「予奪」の予は授ける意。 |
| 余 | <img src="ivs/4f59.svg" width="56" alt="餘"> | <img src="ivs/4f59-ivs.svg" width="56" alt="余"> | `余󠄀` | `U+E0100` | 一人称の「われ」。 |
| 灯 | <img src="ivs/706f.svg" width="56" alt="燈"> | <img src="ivs/706f-ivs.svg" width="56" alt="灯"> | `灯󠄀` | `U+E0100` | 激しく燃える火。 |
| 叱 | <img src="ivs/53f1.svg" width="56" alt="𠮟"> | <img src="ivs/53f1-ivs.svg" width="56" alt="叱"> | `叱󠄀` | `U+E0100` | 口を開くさま（カ）。「しかる」の右側を「匕」とする場合にも。 |
| 芸 | <img src="ivs/82b8.svg" width="56" alt="藝"> | <img src="ivs/82b8-ivs.svg" width="56" alt="四画の草冠の芸"> | `芸󠄂` | **`U+E0102`** | 「芸香」の芸（ウン）は香草の名。草を刈る意もある。 |
| 欠 | <img src="ivs/6b20.svg" width="56" alt="缺"> | <img src="ivs/6b20-ivs.svg" width="56" alt="欠"> | `欠󠄀` | `U+E0100` | あくび。例「欠伸」「欠申」。 |
| 体 | <img src="ivs/4f53.svg" width="56" alt="體"> | <img src="ivs/4f53-ivs.svg" width="56" alt="体"> | `体󠄀` | `U+E0100` | 粗末なこと、劣ること（ホン）。 |
| 担 | <img src="ivs/62c5.svg" width="56" alt="擔"> | <img src="ivs/62c5-ivs.svg" width="56" alt="担"> | `担󠄀` | `U+E0100` | 高く上がること（ケツ）。例「担撟」。 |
| 胆 | <img src="ivs/80c6.svg" width="56" alt="膽"> | <img src="ivs/80c6-ivs.svg" width="56" alt="胆"> | `胆󠄀` | `U+E0100` | 肌脱ぎになること。例「肉胆」。 |
| 浜 | <img src="ivs/6d5c.svg" width="56" alt="濱"> | <img src="ivs/6d5c-ivs.svg" width="56" alt="浜"> | `浜󠄀` | `U+E0100` | 風や波を避けて舟を引き入れる水路。 |
| 糸 | <img src="ivs/7cf8.svg" width="56" alt="絲"> | <img src="ivs/7cf8-ivs.svg" width="56" alt="糸"> | `糸󠄀` | `U+E0100` | 細い糸、糸一筋（ベキ）。 |
| 缶 | <img src="ivs/7f36.svg" width="56" alt="罐"> | <img src="ivs/7f36-ivs.svg" width="56" alt="缶"> | `缶󠄀` | `U+E0100` | 水や酒を入れるかめ。打楽器にもなる。 |
| 虫 | <img src="ivs/866b.svg" width="56" alt="蟲"> | <img src="ivs/866b-ivs.svg" width="56" alt="虫"> | `虫󠄀` | `U+E0100` | マムシ（キ）。 |
| 蚕 | <img src="ivs/8695.svg" width="56" alt="蠶"> | <img src="ivs/8695-ivs.svg" width="56" alt="蚕"> | `蚕󠄀` | `U+E0100` | ミミズ（テン）。 |
| 証 | <img src="ivs/8a3c.svg" width="56" alt="證"> | <img src="ivs/8a3c-ivs.svg" width="56" alt="証"> | `証󠄀` | `U+E0100` | いさめること。 |

## 文脈による字形選択との関係

文脈による字形選択（`calt`）が有効なとき、「余輩」の「余」は文脈辞書の規則により「余」と表示されます。「余は」に該当する規則はないため、「余」は通常の「餘」となります。

IVSによる指定は文脈による字形選択に優先します。上表からコピーした「余」は、後に続く文字に関係なく「余」と表示されます。

## 指定した字形が出ないとき

馬酔木明朝を指定し、IVSに対応するアプリで表示してください。異体字セレクタが抜けると指定が無効になります。上表の「コピー用」欄から再度コピーし、漢字と異体字セレクタを一緒に貼り付けてください。

上表の17組は、[Unicodeの異体字データベース（IVD）](https://www.unicode.org/ivd/)に登録されたIVSです。

## 語義の出典

[旧版の資料「二つ以上の旧字をもつ漢字」](https://metasta.github.io/asebi/annex/note.html)（『新字源 改訂版』に基づく）から、15字の主な語義をまとめました。残る2字の出典は次の通りです。

- **芸**　[『漢字ペディア』の「芸」](https://www.kanjipedia.jp/kanji/0000365500)
- **叱**　[『異體字字典』の「叱」](https://dict.variants.moe.edu.tw/dictView.jsp?ID=80365)・[文化審議会国語分科会の資料](https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/kokugo_59/pdf/shiryo_2.pdf#page=54)

## 次期版で追加する「亘」のIVS

馬酔木明朝 2.007 では「亘」「亙」ともに「亙」と表示されます。次期版でも通常の表示は同じです。「亘」の中央に「日」を置く字形は、次のIVSで指定できます。

| 漢字 | 通常 | 指定後 | コピー用 | セレクタ | 指定後の字形の用例・意味 |
| :---: | :---: | :---: | :---: | :---: | --- |
| 亘 | <img src="ivs/4e98.svg" width="56" alt="亙"> | <img src="ivs/4e98-ivs.svg" width="56" alt="亘"> | `亘󠄀` | `U+E0100` | [「亘」（セン）](https://kotobank.jp/word/亘-493796)は、めぐる意。 |

[「𠄢」「𠄢」](glyph-records/28.md#u20122)には、次期版で上表の「指定後」と同じ字形を採用します。この2字には異体字セレクタを付ける必要はありません。
