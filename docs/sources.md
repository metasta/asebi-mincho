# 字形の由来

## 素材としたフォント

馬酔木明朝 2.007 では、漢字の大半を一点明朝正字から、かな・欧文・約物・記号の大半を錦明朝から採りました。

| フォント名 | 採用した字形 |
| --- | --- |
| [一点明朝正字 v1.1](https://github.com/epistularum/kanji-restoration/releases/tag/v1.1) | 漢字、杭州数字、囲み文字、元号の合字、部首記号、点線の丸など。 |
| [錦明朝](https://www.akenotsuki.com/eyeben/fonts/nishiki.html) 1.111 | ひらがな・全角カタカナ、ラテン文字・ギリシャ文字・キリル文字、約物・記号の大半。 |
| [三番明朝 1.001](https://www.akenotsuki.com/eyeben/fonts/sammin.html) | 半角カタカナ・半角約物のほか、錦明朝にない組文字「㌀」や部首記号「⺅」など。 |
| [IPAmj明朝 006.01](https://moji.or.jp/mojikiban/font/) | 「豫」「餘」と書き分けるための「予」「余」など。 |

## 馬酔木明朝での作字と調整

[字形一覧（開発版・PDF・6ページ）](glyphs.pdf)では、下の表と同じ順に見本と文字コードを掲載しました。素材と比較する場合は、右に馬酔木明朝の字形を示しました。

<table>
<thead>
<tr><th>目的</th><th>対象</th><th>作字・調整の内容</th></tr>
</thead>
<tbody>
<tr><th rowspan="5">収録範囲の補完<br><a href="glyphs.pdf#page=1">1頁</a>・<a href="glyphs.pdf#page=2">2頁</a></th><td>漢字50字</td><td>一点明朝正字にない字は、同じフォントにある漢字の部品から作りました。</td></tr>
<tr><td>漢数字「〇」</td><td>線の太さが一定の正円を作りました。</td></tr>
<tr><td>蚕</td><td>「蠶」と書き分けるため、IPAmj明朝の「蚕」をもとに作字しました。</td></tr>
<tr><td>漢文訓読用記号</td><td>本文より小さく組むため、線を太めにしました。竪点は錦明朝の縦線から、レ点は一点明朝正字の「レ」から、返り点の漢字は本文の字形から作りました。</td></tr>
<tr><td>波ダッシュと括弧片</td><td>横組みでも縦組みでも、隣の字と線がつながる形にしました。</td></tr>
<tr><th rowspan="3">字形の統一<br><a href="glyphs.pdf#page=3">3頁</a></th><td>𨜮・𨜮</td><td><a href="https://github.com/ichitenfont/inheritedglyphs/blob/master/component_of_recom_inherited_glyphs-1.37.pdf#page=101">『檢校表』</a>に基づき、左端の最上画を横画に統一しました。両字の素材は一点明朝正字の「𨜮」です。</td></tr>
<tr><td>株式会社の合字</td><td>一点明朝正字の合字にある「会」を、本文と同じ「會」に改めました。縦組みの配置はIPAmj明朝を参考にしました。</td></tr>
<tr><td>罫線11字</td><td>錦明朝の罫線と太さを統一するため、一点明朝正字の罫線を少し細くしました。</td></tr>
<tr><th>バランスの調整<br><a href="glyphs.pdf#page=3">3頁</a></th><td>音・書・材</td><td>一点明朝正字の字形をもとに、画の長さや位置を微調整しました。</td></tr>
<tr><th rowspan="3">横組みと縦組み<br><a href="glyphs.pdf#page=4">4頁</a></th><td>元号の合字</td><td>横組みには一点明朝正字の合字を採用し、縦組みには本文の漢字を上下に並べた字形を作りました。</td></tr>
<tr><td>くの字点</td><td>錦明朝のくの字点をもとに、横組み用は「へ」、縦組み用は「く」の形にしました。</td></tr>
<tr><td>全角ハイフンマイナス・全角セミコロン</td><td>縦組み用に、錦明朝の字形を右に90度回転しました。</td></tr>
<tr><th>結合記号の配置<br><a href="glyphs.pdf#page=5">5頁</a></th><td>点線の丸と結合記号</td><td>一点明朝正字の点線の丸に、錦明朝の結合記号44種を一つずつ重ね、記号の位置を定めました。</td></tr>
<tr><th rowspan="2">送り幅の設定<br><a href="glyphs.pdf#page=5">5頁</a>・<a href="glyphs.pdf#page=6">6頁</a></th><td>結合記号44種のうち6字</td><td>錦明朝では送り幅のある記号です。前の文字に重ねるため、送り幅を0にしました。</td></tr>
<tr><td>ギリシャ文字・キリル文字</td><td>錦明朝でプロポーショナル組み（<code>palt</code>）を指定したときの送り幅と字の位置を、そのまま馬酔木明朝の横組みの既定としました。縦組み用には、字形を右に90度回転しました。</td></tr>
</tbody>
</table>

## 文字別の索引

素材のフォント名と、馬酔木明朝での作字・調整の内容を、文字か文字コードで検索できます。

- [漢字の一覧（12,103字）](kanji.txt)
- [漢字以外の一覧（2,267字）](non-kanji.txt)

漢字の字形を選んだ根拠は、[漢字の字形選定と照合記録](glyph-differences.md)に記しました。

[文字の収録範囲](coverage.md) ・ [馬酔木明朝のREADMEに戻る](../README.md#字形の由来)
