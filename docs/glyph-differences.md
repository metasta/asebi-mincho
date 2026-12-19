# 漢字の字形選定と照合記録

馬酔木明朝の漢字の大半には、[一点明朝正字 v1.1](https://github.com/epistularum/kanji-restoration/releases/tag/v1.1) の字形を採用しました。一点明朝正字にない字や、同版の[選定表](https://github.com/epistularum/kanji-restoration/blob/v1.1/seiji.tsv)からは字書との照合を確認できない字について、馬酔木明朝でどの字形を採るか、その根拠を記します。

[漢字・符号位置の索引](glyph-index.md)　[再照合済みの記録](#reviewed)

## 字形の選定基準

[一点明朝正字の字形選定基準](https://github.com/epistularum/kanji-restoration/blob/v1.1/README.md#正字-criteria)に基づき、『大漢和辞典』『漢語大字典』『異體字字典』で字の音と意味、異体字の関係を調べます。二書以上の一致が得られない場合や、字の成り立ちと矛盾する場合は、原典にも当たります。

[原典](https://github.com/epistularum/kanji-restoration/blob/v1.1/README.md#sources)は『中華大字典』『康熙字典』『正字通』『字彙』です。各字の「字書の照合箇所」に、調べた範囲と結果を記します。『大漢和辞典』のUCS対応表で確認した親字番号だけでは、同書がどの音義や異体関係を認めたかは判断できません。

### 字書の照合結果と選定図の読み方

馬酔木明朝では、[一点明朝正字の選定図](https://github.com/epistularum/kanji-restoration/blob/v1.1/source/flow_chart.svg)を次の通り解釈しました。図の出発点（`reference source`）では、字書の照合結果に応じて甲・乙のどちらかに進みます。

- [**甲　対象字を残す根拠がある場合**](#keep)（`keep`）　字書が対象字を独立の字と認める場合です。他の字と同字とする記載が一部の音義に限られ、対象字に固有の音義もある場合を含みます。
- [**乙　置換先が一つに定まる場合**](#replace)（`replace`）　字書が対象字を他の字の異体字とし、対象字の音義がその字にも認められる場合です。音義によって別々の字の異体字となる場合も、対象字に固有の音義がなく、字書や原典の記載から置換先が一字に定まれば、乙に進みます。

最初の `keep` と `replace` は仮の判断です。選んだ方を上から順にたどり、最初に該当する項で、対象字の字形を維持するか、別の字形に置換するかを決めます。置換の対象は、入力した文字に対してフォントが表示する字形です。

図の「六書」に関する判断では、『說文解字』などの字源資料に基づいて字の成り立ちを調べます。形声字なら、意味を示す部分（意符）と音を示す部分（音符）を確かめます。

<a name="keep"></a>

### 甲　対象字を残す根拠がある場合

1. **俗字・誤字・訛字に当たる場合**　対象字の構成がもとの字の成り立ちに反する場合（`breaks 六書`）は、もとの字の字形に置換します。反しない場合は対象字を維持します。
2. **他の字の新字に当たる場合**　下記の「別義での現用」によって判断します。
3. **別の字との混同による誤用がある場合**（`misuse`）　新字と同じく「別義での現用」によって判断します。
4. **第1項から第3項までのどれにも該当しない場合**　一点明朝正字のもとになったフォント「一点明朝」の字形が[傳承字形基準](https://github.com/ichitenfont/inheritedglyphs/blob/master/Readme_eng.md)に合致するかを確かめます（`follows i.ming`）。合致する場合はその字形を維持し、合致しない場合は基準に沿った字形に改めます。

**別義での現用**　対象字に、置換先の字とは異なる本来の意味があるかを調べます。その意味での用法が現代日本語に残り、置換すると両者の区別がつかなくなる場合は、対象字を維持します。別義の現用字との混同が生じない場合は置換します。基準本文の現用に関する規定は、図の二つの `considerable overlapping` に当たると解釈しました。

<a name="replace"></a>

### 乙　置換先が一つに定まる場合

1. **日本で対象字に独自の意味が定着した場合**（`novel meaning`）　対象字を維持します。定着の根拠として、辞書の記載や互いに独立した複数の用例を調べます。
2. **字書が対象字を正字としても立てる場合**　置換先の字よりも対象字の方が字の成り立ちに忠実な場合に限り、対象字を維持します（`repairs 六書`）。それ以外は置換します。
3. **漢和辞典5種のうち、少なくとも1種の対照表に対象字が親字として載る場合**　対象字の構成がもとの字の成り立ちに反する場合（`breaks 六書`）は置換し、反しない場合は維持します。
4. **5種のどの対照表にも対象字が親字として載らない場合**　置換します。

選定図には、第3項・第4項の「独立の親字」（`separate 親字`）をどの字書で確かめるかの明記がありません。馬酔木明朝では、第1項にも第2項にも該当しない場合に、一点明朝正字 v1.1 に付属する[漢和辞典5種の対照表](https://github.com/epistularum/kanji-restoration/tree/v1.1/source/itaiji)で「親字」欄を調べます。対象は『新字源』『新漢語林』『全訳漢字海』『漢字源』『漢検漢字辞典』です。『漢語大字典』などに独立の見出しがあるだけでは、第3項には進みません。

### 選定図と基準本文の関係

[基準本文](https://github.com/epistularum/kanji-restoration/blob/v1.1/README.md#正字-criteria)では、俗字・新字は原則として置換します。選定図には、これらの字を維持する条件もあります。馬酔木明朝では、甲の第1項・第2項の通り、図の条件に従って判断します。

また、選定図に独立の分岐がない次の二つの規定も適用します。

- **部品の配置**　同じ部品の配置だけが異なる異体字には、現代の通用形を採ります。
- **部品の置換**　単独で置換の対象となる字が他の字の一部に現れる場合にも、同じ置換を適用します。馬酔木明朝では、字全体について判断した後に各部品を調べます。

### 馬酔木明朝で補った点

- **上記の字書と原典に記載がない字**　他の字書や文献で音義と字形を確かめ、その結果に基づいて甲・乙のどちらに進むかを決めます。
- **一点明朝にない字**　甲の第4項で検討する字形が一点明朝にない場合は、作字に必要な各部品を[『部件檢校表』](https://github.com/ichitenfont/inheritedglyphs/blob/master/component_of_recom_inherited_glyphs-1.37.pdf)や[『推薦形體表』](https://github.com/ichitenfont/inheritedglyphs/blob/master/table_of_recom_inherited_glyphs-1.04.pdf)と照合します。
- **互換漢字**　Unicode正規化（NFC）の前後で表示を保つため、正準等価な字は原則として字形を共用し、記録を一つの項にまとめます。

### 適用例

- **甲の第4項　[㗙](glyph-records/01.md#u35d9)**　「謅」と同字とするのは、出まかせを口にする意味に限られます。「㗙」には叱る声を表す用法もあるため、甲に進みました。俗字・誤字・訛字・新字とする根拠も、誤用とする根拠も確認できません。「口」と「芻」は傳承字形基準に合致するため、一点明朝の字形を維持しました。
- **乙の第2項　[㑃](glyph-records/01.md#u3443)**　『異體字字典』は「㑃」を「拗」の異体字とし、正字としても立てますが、その音義は「拗」にもあります。日本で独自の意味が定着したことは確認できず、人偏の方が手偏よりも字の成り立ちに忠実とする根拠もないため、「拗」の字形に置換しました。
- **乙の第4項　[㖭](glyph-records/01.md#u35ad)**　「舔」と同字で、日本で独自の意味が定着したことは確認できません。『異體字字典』は「㖭」を正字としては立てません。『漢語大字典』には「㖭」の見出しがありますが、漢和辞典5種の対照表の「親字」欄にはないため、2.008では「舔」の字形に置換します。
- **部品の置換　[㦣](glyph-records/01.md#u39a3)**　甲の第4項で「㦣」を維持すると判断しました。ただし、[選定表](https://github.com/epistularum/kanji-restoration/blob/v1.1/seiji.tsv#L2336)では「衛」の正字は「衞」です。部品にも同じ置換を適用するため、2.008では「㦣」の上部の「衛」を「衞」に置換します。

<a name="aozora"></a>

## 青空文庫の外字と正字の表示

青空文庫の外字注記で指定された漢字には、作品中の用法に相当する音義を字書で確認できないものがあります。形の似た別の字との混同や、底本の誤植、電子化の際の誤入力などの可能性があります。

馬酔木明朝では、これらの漢字にも他の漢字と同じ字形選定基準を適用します。外字注記で指定された字が、本来の字と形の似た別の字だった場合には、正字形への置換によって、本来の字との形の類似まで見て取れなくなることがあります。

一例を挙げます。心猿[「荷風翁の發句」](https://www.aozora.gr.jp/cards/001336/files/51296_70779.html)青空文庫版に引用された『断腸亭日乗』の一節に「尾張町に𩚅し」とあります。一方、所由美は[「『断腸亭日乗』と江戸浅草」](https://journal.kci.go.kr/JJC/archive/articlePdf?artiId=ART002140949#page=11)で、同じ箇所を「尾張町に飰し」と引きます。

「飰」（食偏に卞）は「飯」の異体字です。「𩚅」（食偏に卜）とは形がよく似ており、両字の混同の可能性があります。

ところが、字書によれば「𩚅」は「飼」の異体字です。馬酔木明朝では「𩚅」を「飼」の字形に置換するため、先の一節は「尾張町に飼し」と表示されます。

| 青空文庫の外字注記 | 所由美による引用 | 馬酔木明朝での表示 |
| :---: | :---: | :---: |
| <img src="glyph-records/forms/29685-seiji.svg" width="104" height="104" alt="𩚅（食偏に卜）"> | <img src="glyph-records/forms/98f0-iming.svg" width="104" height="104" alt="飰（食偏に卞）"> | <img src="glyph-records/forms/29685.svg" width="104" height="104" alt="飼"> |

このため、馬酔木明朝が青空文庫の外字注記で指定された漢字を収録することは、青空文庫の作品をすべて正字で読めることを意味しません。

[「𩚅」の照合記録](glyph-records/22.md#u29685)

<a name="previous"></a><a name="統合漢字の照合記録"></a><a name="reviewed"></a>

## 再照合済みの記録（412件）

対象字を選ぶと、調査と判断の記録を読めます。各項の「字書の照合箇所」または「資料の照合箇所」に、調べた範囲と結果を記しました。

表の「変更なし」は、馬酔木明朝 2.007 と 2.008 で字形が同じことを示します。[㖭](glyph-records/01.md#u35ad)・[㟛](glyph-records/01.md#u37db)・[㦣](glyph-records/01.md#u39a3)・[蝫](glyph-records/25.md#u876b)・[蝫](glyph-records/25.md#u2f9bd)・[𤲒](glyph-records/10.md#u24c92)・[𤲒](glyph-records/10.md#u2f937)・[洖](glyph-records/05.md#u6d16)・[洖](glyph-records/05.md#u2f8ff)・[𣅡](glyph-records/12.md#u23161)・[𦣇](glyph-records/13.md#u268c7)・[𦌾](glyph-records/24.md#u2633e)・[𦌾](glyph-records/24.md#u2f977)・[罺](glyph-records/05.md#u7f7a)・[罺](glyph-records/05.md#u2f976)・[䍙](glyph-records/27.md#u4359)・[䍙](glyph-records/27.md#u2f974)・[㬙](glyph-records/27.md#u3b19)・[㬙](glyph-records/27.md#u2f8ce)・[䄯](glyph-records/27.md#u412f)・[䄯](glyph-records/27.md#u2f958)・[䧦](glyph-records/27.md#u49e6)・[䧦](glyph-records/27.md#u2f9f2)・[䩮](glyph-records/27.md#u4a6e)・[䩮](glyph-records/27.md#u2f9f8)・[䬳](glyph-records/27.md#u4b33)・[䬳](glyph-records/27.md#u2fa03)・[䐋](glyph-records/28.md#u440b)・[䐋](glyph-records/28.md#u2f984)・[䚾](glyph-records/28.md#u46be)・[䚾](glyph-records/28.md#u2f9cd)・[咞](glyph-records/28.md#u549e)・[咞](glyph-records/28.md#u2f83c)・[𠄢](glyph-records/28.md#u20122)・[𠄢](glyph-records/28.md#u2f803)・[𪊑](glyph-records/28.md#u2a291)・[𪊑](glyph-records/28.md#u2fa14)・[𦓚](glyph-records/29.md#u264da)・[𦓚](glyph-records/29.md#u2f97b)・[𦰶](glyph-records/29.md#u26c36)・[𦰶](glyph-records/29.md#u2f9a4)・[𧲨](glyph-records/29.md#u27ca8)・[𧲨](glyph-records/29.md#u2f9d3)・[𠨬](glyph-records/30.md#u20a2c)・[𠨬](glyph-records/30.md#u2f834)・[𡓤](glyph-records/30.md#u214e4)・[𡓤](glyph-records/30.md#u2f859)・[𣊸](glyph-records/30.md#u232b8)・[𣊸](glyph-records/30.md#u2f897)・[𣢧](glyph-records/30.md#u238a7)・[𣢧](glyph-records/30.md#u2f8f0)・[𥮫](glyph-records/30.md#u25bab)・[𥮫](glyph-records/30.md#u2f961)・[𧏊](glyph-records/30.md#u273ca)・[𧏊](glyph-records/30.md#u2f9ab)・[𨜮](glyph-records/30.md#u2872e)・[𨜮](glyph-records/30.md#u2f9e5)・[𤿎](glyph-records/31.md#u24fce)・[𪕱](glyph-records/31.md#u2a571)・[瑘](glyph-records/32.md#u7458)・[盽](glyph-records/32.md#u76fd)・[磵](glyph-records/32.md#u78f5)・[𡃤](glyph-records/32.md#u210e4)・[𡚁](glyph-records/32.md#u21681)・[𡥅](glyph-records/32.md#u21945)・[𥦽](glyph-records/32.md#u259bd)・[𨈭](glyph-records/32.md#u2822d)・[𫾻](glyph-records/32.md#u2bfbb)・[䔵](glyph-records/33.md#u4535)・[蕳](glyph-records/33.md#u8573)・[𡉏](glyph-records/33.md#u2124f)・[塜](glyph-records/34.md#u585c)・[苼](glyph-records/34.md#u82fc)・[𩬡](glyph-records/34.md#u29b21)・[𫠘](glyph-records/35.md#u2b818)・[𫢏](glyph-records/35.md#u2b88f)・[𮯇](glyph-records/35.md#u2ebc7)・[𮯎](glyph-records/35.md#u2ebce)・[𫕟](glyph-records/36.md#u2b55f)・[𦄂](glyph-records/37.md#u26102)・[𡵧](glyph-records/38.md#u21d67)・[𠗕](glyph-records/38.md#u205d5)・[𠼅](glyph-records/38.md#u20f05)・[𣀊](glyph-records/39.md#u2300a)・[𣀊](glyph-records/39.md#u2f8ca)・[𤗼](glyph-records/39.md#u245fc)・[𤥭](glyph-records/39.md#u2496d)・[𣾎](glyph-records/39.md#u23f8e)・[𣾎](glyph-records/39.md#u2f911)・[𦞵](glyph-records/40.md#u267b5)・[𦞵](glyph-records/40.md#u2f988)・[𩍈](glyph-records/41.md#u29348)・[𪂬](glyph-records/41.md#u2a0ac)・[𫂙](glyph-records/42.md#u2b099)・[𭧴](glyph-records/43.md#u2d9f4)の95字は 2.008 で字形を変更しました。

[続けて読む　01](glyph-records/01.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [㐌 `U+340C`](glyph-records/01.md#u340c) | <img src="glyph-records/forms/340c-seiji.svg" alt="一点明朝正字の㐌" width="42" height="42"> | <img src="glyph-records/forms/340c.svg" alt="馬酔木明朝 2.007 の㐌" width="42" height="42"> | 変更なし |
| [㑃 `U+3443`](glyph-records/01.md#u3443) | <img src="glyph-records/forms/3443-seiji.svg" alt="一点明朝正字の㑃" width="42" height="42"> | <img src="glyph-records/forms/3443.svg" alt="馬酔木明朝 2.007 の㑃" width="42" height="42"> | 変更なし |
| [㓐 `U+34D0`](glyph-records/01.md#u34d0) | <img src="glyph-records/forms/34d0-seiji.svg" alt="一点明朝正字の㓐" width="42" height="42"> | <img src="glyph-records/forms/34d0.svg" alt="馬酔木明朝 2.007 の㓐" width="42" height="42"> | 変更なし |
| [㔇 `U+3507`](glyph-records/01.md#u3507) | <img src="glyph-records/forms/3507-seiji.svg" alt="一点明朝正字の㔇" width="42" height="42"> | <img src="glyph-records/forms/3507.svg" alt="馬酔木明朝 2.007 の㔇" width="42" height="42"> | 変更なし |
| [㔕 `U+3515`](glyph-records/01.md#u3515) | <img src="glyph-records/forms/3515-seiji.svg" alt="一点明朝正字の㔕" width="42" height="42"> | <img src="glyph-records/forms/3515.svg" alt="馬酔木明朝 2.007 の㔕" width="42" height="42"> | 変更なし |
| [㔕 `U+2F824`](glyph-records/01.md#u2f824) | 未収録 | <img src="glyph-records/forms/2f824.svg" alt="馬酔木明朝 2.007 の㔕" width="42" height="42"> | 変更なし |
| [㕒 `U+3552`](glyph-records/01.md#u3552) | <img src="glyph-records/forms/3552-seiji.svg" alt="一点明朝正字の㕒" width="42" height="42"> | <img src="glyph-records/forms/3552.svg" alt="馬酔木明朝 2.007 の㕒" width="42" height="42"> | 変更なし |
| [㖗 `U+3597`](glyph-records/01.md#u3597) | <img src="glyph-records/forms/3597-seiji.svg" alt="一点明朝正字の㖗" width="42" height="42"> | <img src="glyph-records/forms/3597.svg" alt="馬酔木明朝 2.007 の㖗" width="42" height="42"> | 変更なし |
| [㖭 `U+35AD`](glyph-records/01.md#u35ad) | <img src="glyph-records/forms/35ad-seiji.svg" alt="一点明朝正字の㖭" width="42" height="42"> | <img src="glyph-records/forms/35ad.svg" alt="馬酔木明朝 2.007 の㖭" width="42" height="42"> | <img src="glyph-records/forms/35ad-next.svg" alt="㖭の2.008の字形" width="42" height="42"> |
| [㗙 `U+35D9`](glyph-records/01.md#u35d9) | <img src="glyph-records/forms/35d9-seiji.svg" alt="一点明朝正字の㗙" width="42" height="42"> | <img src="glyph-records/forms/35d9.svg" alt="馬酔木明朝 2.007 の㗙" width="42" height="42"> | 変更なし |
| [㟐 `U+37D0`](glyph-records/01.md#u37d0) | <img src="glyph-records/forms/37d0-seiji.svg" alt="一点明朝正字の㟐" width="42" height="42"> | <img src="glyph-records/forms/37d0.svg" alt="馬酔木明朝 2.007 の㟐" width="42" height="42"> | 変更なし |
| [㟛 `U+37DB`](glyph-records/01.md#u37db) | <img src="glyph-records/forms/37db-seiji.svg" alt="一点明朝正字の㟛" width="42" height="42"> | <img src="glyph-records/forms/37db.svg" alt="馬酔木明朝 2.007 の㟛" width="42" height="42"> | <img src="glyph-records/forms/37db-proposal.svg" alt="㟛の2.008の字形" width="42" height="42"> |
| [㠝 `U+381D`](glyph-records/01.md#u381d) | <img src="glyph-records/forms/381d-seiji.svg" alt="一点明朝正字の㠝" width="42" height="42"> | <img src="glyph-records/forms/381d.svg" alt="馬酔木明朝 2.007 の㠝" width="42" height="42"> | 変更なし |
| [㢧 `U+38A7`](glyph-records/01.md#u38a7) | <img src="glyph-records/forms/38a7-seiji.svg" alt="一点明朝正字の㢧" width="42" height="42"> | <img src="glyph-records/forms/38a7.svg" alt="馬酔木明朝 2.007 の㢧" width="42" height="42"> | 変更なし |
| [㤉 `U+3909`](glyph-records/01.md#u3909) | <img src="glyph-records/forms/3909-seiji.svg" alt="一点明朝正字の㤉" width="42" height="42"> | <img src="glyph-records/forms/3909.svg" alt="馬酔木明朝 2.007 の㤉" width="42" height="42"> | 変更なし |
| [㦣 `U+39A3`](glyph-records/01.md#u39a3) | <img src="glyph-records/forms/39a3-seiji.svg" alt="一点明朝正字の㦣" width="42" height="42"> | <img src="glyph-records/forms/39a3.svg" alt="馬酔木明朝 2.007 の㦣" width="42" height="42"> | <img src="glyph-records/forms/39a3-mj.svg" alt="㦣の2.008の字形" width="42" height="42"> |
| [㧡 `U+39E1`](glyph-records/01.md#u39e1) | <img src="glyph-records/forms/39e1-seiji.svg" alt="一点明朝正字の㧡" width="42" height="42"> | <img src="glyph-records/forms/39e1.svg" alt="馬酔木明朝 2.007 の㧡" width="42" height="42"> | 変更なし |
| [㭉 `U+3B49`](glyph-records/01.md#u3b49) | <img src="glyph-records/forms/3b49-seiji.svg" alt="一点明朝正字の㭉" width="42" height="42"> | <img src="glyph-records/forms/3b49.svg" alt="馬酔木明朝 2.007 の㭉" width="42" height="42"> | 変更なし |
| [㭉 `U+2F8DE`](glyph-records/01.md#u2f8de) | 未収録 | <img src="glyph-records/forms/2f8de.svg" alt="馬酔木明朝 2.007 の㭉" width="42" height="42"> | 変更なし |
| [㯉 `U+3BC9`](glyph-records/01.md#u3bc9) | <img src="glyph-records/forms/3bc9-seiji.svg" alt="一点明朝正字の㯉" width="42" height="42"> | <img src="glyph-records/forms/3bc9.svg" alt="馬酔木明朝 2.007 の㯉" width="42" height="42"> | 変更なし |
| [㷲 `U+3DF2`](glyph-records/01.md#u3df2) | 未収録 | <img src="glyph-records/forms/3df2.svg" alt="馬酔木明朝 2.007 の㷲" width="42" height="42"> | 変更なし |
| [厜 `U+539C`](glyph-records/01.md#u539c) | <img src="glyph-records/forms/539c-seiji.svg" alt="一点明朝正字の厜" width="42" height="42"> | <img src="glyph-records/forms/539c.svg" alt="馬酔木明朝 2.007 の厜" width="42" height="42"> | 変更なし |
| [哞 `U+54DE`](glyph-records/01.md#u54de) | <img src="glyph-records/forms/54de-seiji.svg" alt="一点明朝正字の哞" width="42" height="42"> | <img src="glyph-records/forms/54de.svg" alt="馬酔木明朝 2.007 の哞" width="42" height="42"> | 変更なし |
| [嗡 `U+55E1`](glyph-records/01.md#u55e1) | <img src="glyph-records/forms/55e1-seiji.svg" alt="一点明朝正字の嗡" width="42" height="42"> | <img src="glyph-records/forms/55e1.svg" alt="馬酔木明朝 2.007 の嗡" width="42" height="42"> | 変更なし |
| [峛 `U+5CDB`](glyph-records/01.md#u5cdb) | <img src="glyph-records/forms/5cdb-seiji.svg" alt="一点明朝正字の峛" width="42" height="42"> | <img src="glyph-records/forms/5cdb.svg" alt="馬酔木明朝 2.007 の峛" width="42" height="42"> | 変更なし |
| [忴 `U+5FF4`](glyph-records/01.md#u5ff4) | <img src="glyph-records/forms/5ff4-seiji.svg" alt="一点明朝正字の忴" width="42" height="42"> | <img src="glyph-records/forms/5ff4.svg" alt="馬酔木明朝 2.007 の忴" width="42" height="42"> | 変更なし |

[続けて読む　02](glyph-records/02.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [慦 `U+6166`](glyph-records/02.md#u6166) | <img src="glyph-records/forms/6166-seiji.svg" alt="一点明朝正字の慦" width="42" height="42"> | <img src="glyph-records/forms/6166.svg" alt="馬酔木明朝 2.007 の慦" width="42" height="42"> | 変更なし |
| [扴 `U+6274`](glyph-records/02.md#u6274) | <img src="glyph-records/forms/6274-seiji.svg" alt="一点明朝正字の扴" width="42" height="42"> | <img src="glyph-records/forms/6274.svg" alt="馬酔木明朝 2.007 の扴" width="42" height="42"> | 変更なし |
| [梌 `U+688C`](glyph-records/02.md#u688c) | <img src="glyph-records/forms/688c-seiji.svg" alt="一点明朝正字の梌" width="42" height="42"> | <img src="glyph-records/forms/688c.svg" alt="馬酔木明朝 2.007 の梌" width="42" height="42"> | 変更なし |
| [毐 `U+6BD0`](glyph-records/02.md#u6bd0) | <img src="glyph-records/forms/6bd0-seiji.svg" alt="一点明朝正字の毐" width="42" height="42"> | <img src="glyph-records/forms/6bd0.svg" alt="馬酔木明朝 2.007 の毐" width="42" height="42"> | 変更なし |
| [洉 `U+6D09`](glyph-records/02.md#u6d09) | <img src="glyph-records/forms/6d09-seiji.svg" alt="一点明朝正字の洉" width="42" height="42"> | <img src="glyph-records/forms/6d09.svg" alt="馬酔木明朝 2.007 の洉" width="42" height="42"> | 変更なし |
| [滆 `U+6EC6`](glyph-records/02.md#u6ec6) | <img src="glyph-records/forms/6ec6-seiji.svg" alt="一点明朝正字の滆" width="42" height="42"> | <img src="glyph-records/forms/6ec6.svg" alt="馬酔木明朝 2.007 の滆" width="42" height="42"> | 変更なし |
| [熞 `U+719E`](glyph-records/02.md#u719e) | <img src="glyph-records/forms/719e-seiji.svg" alt="一点明朝正字の熞" width="42" height="42"> | <img src="glyph-records/forms/719e.svg" alt="馬酔木明朝 2.007 の熞" width="42" height="42"> | 変更なし |
| [狊 `U+72CA`](glyph-records/02.md#u72ca) | <img src="glyph-records/forms/72ca-seiji.svg" alt="一点明朝正字の狊" width="42" height="42"> | <img src="glyph-records/forms/72ca.svg" alt="馬酔木明朝 2.007 の狊" width="42" height="42"> | 変更なし |
| [睌 `U+774C`](glyph-records/02.md#u774c) | <img src="glyph-records/forms/774c-seiji.svg" alt="一点明朝正字の睌" width="42" height="42"> | <img src="glyph-records/forms/774c.svg" alt="馬酔木明朝 2.007 の睌" width="42" height="42"> | 変更なし |
| [箹 `U+7BB9`](glyph-records/02.md#u7bb9) | <img src="glyph-records/forms/7bb9-seiji.svg" alt="一点明朝正字の箹" width="42" height="42"> | <img src="glyph-records/forms/7bb9.svg" alt="馬酔木明朝 2.007 の箹" width="42" height="42"> | 変更なし |

[続けて読む　03](glyph-records/03.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [籪 `U+7C6A`](glyph-records/03.md#u7c6a) | <img src="glyph-records/forms/7c6a-seiji.svg" alt="一点明朝正字の籪" width="42" height="42"> | <img src="glyph-records/forms/7c6a.svg" alt="馬酔木明朝 2.007 の籪" width="42" height="42"> | 変更なし |
| [緉 `U+7DC9`](glyph-records/03.md#u7dc9) | <img src="glyph-records/forms/7dc9-seiji.svg" alt="一点明朝正字の緉" width="42" height="42"> | <img src="glyph-records/forms/7dc9.svg" alt="馬酔木明朝 2.007 の緉" width="42" height="42"> | 変更なし |
| [羵 `U+7FB5`](glyph-records/03.md#u7fb5) | <img src="glyph-records/forms/7fb5-seiji.svg" alt="一点明朝正字の羵" width="42" height="42"> | <img src="glyph-records/forms/7fb5.svg" alt="馬酔木明朝 2.007 の羵" width="42" height="42"> | 変更なし |
| [蒚 `U+849A`](glyph-records/03.md#u849a) | <img src="glyph-records/forms/849a-seiji.svg" alt="一点明朝正字の蒚" width="42" height="42"> | <img src="glyph-records/forms/849a.svg" alt="馬酔木明朝 2.007 の蒚" width="42" height="42"> | 変更なし |
| [蛢 `U+86E2`](glyph-records/03.md#u86e2) | <img src="glyph-records/forms/86e2-seiji.svg" alt="一点明朝正字の蛢" width="42" height="42"> | <img src="glyph-records/forms/86e2.svg" alt="馬酔木明朝 2.007 の蛢" width="42" height="42"> | 変更なし |
| [蛢 `U+2F9BA`](glyph-records/03.md#u2f9ba) | 未収録 | <img src="glyph-records/forms/2f9ba.svg" alt="馬酔木明朝 2.007 の蛢" width="42" height="42"> | 変更なし |
| [蟼 `U+87FC`](glyph-records/03.md#u87fc) | <img src="glyph-records/forms/87fc-seiji.svg" alt="一点明朝正字の蟼" width="42" height="42"> | <img src="glyph-records/forms/87fc.svg" alt="馬酔木明朝 2.007 の蟼" width="42" height="42"> | 変更なし |
| [豰 `U+8C70`](glyph-records/03.md#u8c70) | <img src="glyph-records/forms/8c70-seiji.svg" alt="一点明朝正字の豰" width="42" height="42"> | <img src="glyph-records/forms/8c70.svg" alt="馬酔木明朝 2.007 の豰" width="42" height="42"> | 変更なし |
| [鍎 `U+934E`](glyph-records/03.md#u934e) | <img src="glyph-records/forms/934e-seiji.svg" alt="一点明朝正字の鍎" width="42" height="42"> | <img src="glyph-records/forms/934e.svg" alt="馬酔木明朝 2.007 の鍎" width="42" height="42"> | 変更なし |
| [鸅 `U+9E05`](glyph-records/03.md#u9e05) | <img src="glyph-records/forms/9e05-seiji.svg" alt="一点明朝正字の鸅" width="42" height="42"> | <img src="glyph-records/forms/9e05.svg" alt="馬酔木明朝 2.007 の鸅" width="42" height="42"> | 変更なし |
| [𧿹 `U+27FF9`](glyph-records/03.md#u27ff9) | <img src="glyph-records/forms/27ff9-seiji.svg" alt="一点明朝正字の𧿹" width="42" height="42"> | <img src="glyph-records/forms/27ff9.svg" alt="馬酔木明朝 2.007 の𧿹" width="42" height="42"> | 変更なし |

[続けて読む　04](glyph-records/04.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [乁 `U+4E41`](glyph-records/04.md#u4e41) | <img src="glyph-records/forms/4e41-seiji.svg" alt="一点明朝正字の乁" width="42" height="42"> | <img src="glyph-records/forms/4e41.svg" alt="馬酔木明朝 2.007 の乁" width="42" height="42"> | 変更なし |
| [乁 `U+2F802`](glyph-records/04.md#u2f802) | <img src="glyph-records/forms/2f802-seiji.svg" alt="一点明朝正字の乁" width="42" height="42"> | <img src="glyph-records/forms/2f802.svg" alt="馬酔木明朝 2.007 の乁" width="42" height="42"> | 変更なし |
| [卵 `U+5375`](glyph-records/04.md#u5375) | <img src="glyph-records/forms/5375-seiji.svg" alt="一点明朝正字の卵" width="42" height="42"> | <img src="glyph-records/forms/5375.svg" alt="馬酔木明朝 2.007 の卵" width="42" height="42"> | 変更なし |
| [卵 `U+F91C`](glyph-records/04.md#uf91c) | <img src="glyph-records/forms/f91c-seiji.svg" alt="一点明朝正字の卵" width="42" height="42"> | <img src="glyph-records/forms/f91c.svg" alt="馬酔木明朝 2.007 の卵" width="42" height="42"> | 変更なし |
| [屮 `U+5C6E`](glyph-records/04.md#u5c6e) | <img src="glyph-records/forms/5c6e-seiji.svg" alt="一点明朝正字の屮" width="42" height="42"> | <img src="glyph-records/forms/5c6e.svg" alt="馬酔木明朝 2.007 の屮" width="42" height="42"> | 変更なし |
| [屮 `U+2F878`](glyph-records/04.md#u2f878) | <img src="glyph-records/forms/2f878-seiji.svg" alt="一点明朝正字の屮" width="42" height="42"> | <img src="glyph-records/forms/2f878.svg" alt="馬酔木明朝 2.007 の屮" width="42" height="42"> | 変更なし |
| [廾 `U+5EFE`](glyph-records/04.md#u5efe) | <img src="glyph-records/forms/5efe-seiji.svg" alt="一点明朝正字の廾" width="42" height="42"> | <img src="glyph-records/forms/5efe.svg" alt="馬酔木明朝 2.007 の廾" width="42" height="42"> | 変更なし |
| [廾 `U+2F890`](glyph-records/04.md#u2f890) | <img src="glyph-records/forms/2f890-seiji.svg" alt="一点明朝正字の廾" width="42" height="42"> | <img src="glyph-records/forms/2f890.svg" alt="馬酔木明朝 2.007 の廾" width="42" height="42"> | 変更なし |
| [甾 `U+753E`](glyph-records/04.md#u753e) | <img src="glyph-records/forms/753e-seiji.svg" alt="一点明朝正字の甾" width="42" height="42"> | <img src="glyph-records/forms/753e.svg" alt="馬酔木明朝 2.007 の甾" width="42" height="42"> | 変更なし |
| [甾 `U+2F936`](glyph-records/04.md#u2f936) | <img src="glyph-records/forms/2f936-seiji.svg" alt="一点明朝正字の甾" width="42" height="42"> | <img src="glyph-records/forms/2f936.svg" alt="馬酔木明朝 2.007 の甾" width="42" height="42"> | 変更なし |
| [立 `U+7ACB`](glyph-records/04.md#u7acb) | <img src="glyph-records/forms/7acb-seiji.svg" alt="一点明朝正字の立" width="42" height="42"> | <img src="glyph-records/forms/7acb.svg" alt="馬酔木明朝 2.007 の立" width="42" height="42"> | 変更なし |
| [立 `U+F9F7`](glyph-records/04.md#uf9f7) | <img src="glyph-records/forms/f9f7-seiji.svg" alt="一点明朝正字の立" width="42" height="42"> | <img src="glyph-records/forms/f9f7.svg" alt="馬酔木明朝 2.007 の立" width="42" height="42"> | 変更なし |
| [練 `U+7DF4`](glyph-records/04.md#u7df4) | <img src="glyph-records/forms/7df4-seiji.svg" alt="一点明朝正字の練" width="42" height="42"> | <img src="glyph-records/forms/7df4.svg" alt="馬酔木明朝 2.007 の練" width="42" height="42"> | 変更なし |
| [練 `U+FAB0`](glyph-records/04.md#ufab0) | <img src="glyph-records/forms/fab0-seiji.svg" alt="一点明朝正字の練" width="42" height="42"> | <img src="glyph-records/forms/fab0.svg" alt="馬酔木明朝 2.007 の練" width="42" height="42"> | 変更なし |
| [舁 `U+8201`](glyph-records/04.md#u8201) | <img src="glyph-records/forms/8201-seiji.svg" alt="一点明朝正字の舁" width="42" height="42"> | <img src="glyph-records/forms/8201.svg" alt="馬酔木明朝 2.007 の舁" width="42" height="42"> | 変更なし |
| [舁 `U+2F893`](glyph-records/04.md#u2f893) | <img src="glyph-records/forms/2f893-seiji.svg" alt="一点明朝正字の舁" width="42" height="42"> | <img src="glyph-records/forms/2f893.svg" alt="馬酔木明朝 2.007 の舁" width="42" height="42"> | 変更なし |
| [㓟 `U+34DF`](glyph-records/04.md#u34df) | <img src="glyph-records/forms/34df-seiji.svg" alt="一点明朝正字の㓟" width="42" height="42"> | <img src="glyph-records/forms/34df.svg" alt="馬酔木明朝 2.007 の㓟" width="42" height="42"> | 変更なし |
| [㓟 `U+2F81F`](glyph-records/04.md#u2f81f) | 未収録 | <img src="glyph-records/forms/2f81f.svg" alt="馬酔木明朝 2.007 の㓟" width="42" height="42"> | 変更なし |
| [嗂 `U+55C2`](glyph-records/04.md#u55c2) | <img src="glyph-records/forms/55c2-seiji.svg" alt="一点明朝正字の嗂" width="42" height="42"> | <img src="glyph-records/forms/55c2.svg" alt="馬酔木明朝 2.007 の嗂" width="42" height="42"> | 変更なし |
| [嗂 `U+2F84A`](glyph-records/04.md#u2f84a) | 未収録 | <img src="glyph-records/forms/2f84a.svg" alt="馬酔木明朝 2.007 の嗂" width="42" height="42"> | 変更なし |

[続けて読む　05](glyph-records/05.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [嬨 `U+5B28`](glyph-records/05.md#u5b28) | <img src="glyph-records/forms/5b28-seiji.svg" alt="一点明朝正字の嬨" width="42" height="42"> | <img src="glyph-records/forms/5b28.svg" alt="馬酔木明朝 2.007 の嬨" width="42" height="42"> | 変更なし |
| [嬨 `U+FA81`](glyph-records/05.md#ufa81) | 未収録 | <img src="glyph-records/forms/fa81.svg" alt="馬酔木明朝 2.007 の嬨" width="42" height="42"> | 変更なし |
| [庰 `U+5EB0`](glyph-records/05.md#u5eb0) | <img src="glyph-records/forms/5eb0-seiji.svg" alt="一点明朝正字の庰" width="42" height="42"> | <img src="glyph-records/forms/5eb0.svg" alt="馬酔木明朝 2.007 の庰" width="42" height="42"> | 変更なし |
| [庰 `U+2F88B`](glyph-records/05.md#u2f88b) | 未収録 | <img src="glyph-records/forms/2f88b.svg" alt="馬酔木明朝 2.007 の庰" width="42" height="42"> | 変更なし |
| [揤 `U+63E4`](glyph-records/05.md#u63e4) | <img src="glyph-records/forms/63e4-seiji.svg" alt="一点明朝正字の揤" width="42" height="42"> | <img src="glyph-records/forms/63e4.svg" alt="馬酔木明朝 2.007 の揤" width="42" height="42"> | 変更なし |
| [揤 `U+2F8BD`](glyph-records/05.md#u2f8bd) | 未収録 | <img src="glyph-records/forms/2f8bd.svg" alt="馬酔木明朝 2.007 の揤" width="42" height="42"> | 変更なし |
| [洖 `U+6D16`](glyph-records/05.md#u6d16) | <img src="glyph-records/forms/6d16-seiji.svg" alt="一点明朝正字の洖" width="42" height="42"> | <img src="glyph-records/forms/6d16.svg" alt="馬酔木明朝 2.007 の洖" width="42" height="42"> | <img src="glyph-records/forms/6d16-next.svg" alt="洖の2.008の字形" width="42" height="42"> |
| [洖 `U+2F8FF`](glyph-records/05.md#u2f8ff) | 未収録 | <img src="glyph-records/forms/2f8ff.svg" alt="馬酔木明朝 2.007 の洖" width="42" height="42"> | <img src="glyph-records/forms/6d16-next.svg" alt="洖の2.008の字形" width="42" height="42"> |
| [罺 `U+7F7A`](glyph-records/05.md#u7f7a) | <img src="glyph-records/forms/7f7a-seiji.svg" alt="一点明朝正字の罺" width="42" height="42"> | <img src="glyph-records/forms/7f7a.svg" alt="馬酔木明朝 2.007 の罺" width="42" height="42"> | <img src="glyph-records/forms/7f7a-next.svg" alt="罺の2.008の字形" width="42" height="42"> |
| [罺 `U+2F976`](glyph-records/05.md#u2f976) | 未収録 | <img src="glyph-records/forms/2f976.svg" alt="馬酔木明朝 2.007 の罺" width="42" height="42"> | <img src="glyph-records/forms/7f7a-next.svg" alt="罺の2.008の字形" width="42" height="42"> |
| [郱 `U+90F1`](glyph-records/05.md#u90f1) | <img src="glyph-records/forms/90f1-seiji.svg" alt="一点明朝正字の郱" width="42" height="42"> | <img src="glyph-records/forms/90f1.svg" alt="馬酔木明朝 2.007 の郱" width="42" height="42"> | 変更なし |
| [郱 `U+2F9E3`](glyph-records/05.md#u2f9e3) | 未収録 | <img src="glyph-records/forms/2f9e3.svg" alt="馬酔木明朝 2.007 の郱" width="42" height="42"> | 変更なし |
| [鄑 `U+9111`](glyph-records/05.md#u9111) | <img src="glyph-records/forms/9111-seiji.svg" alt="一点明朝正字の鄑" width="42" height="42"> | <img src="glyph-records/forms/9111.svg" alt="馬酔木明朝 2.007 の鄑" width="42" height="42"> | 変更なし |
| [鄑 `U+2F9E4`](glyph-records/05.md#u2f9e4) | 未収録 | <img src="glyph-records/forms/2f9e4.svg" alt="馬酔木明朝 2.007 の鄑" width="42" height="42"> | 変更なし |
| [鄛 `U+911B`](glyph-records/05.md#u911b) | <img src="glyph-records/forms/911b-seiji.svg" alt="一点明朝正字の鄛" width="42" height="42"> | <img src="glyph-records/forms/911b.svg" alt="馬酔木明朝 2.007 の鄛" width="42" height="42"> | 変更なし |
| [鄛 `U+2F9E6`](glyph-records/05.md#u2f9e6) | 未収録 | <img src="glyph-records/forms/2f9e6.svg" alt="馬酔木明朝 2.007 の鄛" width="42" height="42"> | 変更なし |
| [駂 `U+99C2`](glyph-records/05.md#u99c2) | <img src="glyph-records/forms/99c2-seiji.svg" alt="一点明朝正字の駂" width="42" height="42"> | <img src="glyph-records/forms/99c2.svg" alt="馬酔木明朝 2.007 の駂" width="42" height="42"> | 変更なし |
| [駂 `U+2FA06`](glyph-records/05.md#u2fa06) | 未収録 | <img src="glyph-records/forms/2fa06.svg" alt="馬酔木明朝 2.007 の駂" width="42" height="42"> | 変更なし |
| [鵧 `U+9D67`](glyph-records/05.md#u9d67) | <img src="glyph-records/forms/9d67-seiji.svg" alt="一点明朝正字の鵧" width="42" height="42"> | <img src="glyph-records/forms/9d67.svg" alt="馬酔木明朝 2.007 の鵧" width="42" height="42"> | 変更なし |
| [鵧 `U+2FA0F`](glyph-records/05.md#u2fa0f) | 未収録 | <img src="glyph-records/forms/2fa0f.svg" alt="馬酔木明朝 2.007 の鵧" width="42" height="42"> | 変更なし |

[続けて読む　06](glyph-records/06.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [嗀 `U+55C0`](glyph-records/06.md#u55c0) | <img src="glyph-records/forms/55c0-seiji.svg" alt="一点明朝正字の嗀" width="42" height="42"> | <img src="glyph-records/forms/55c0.svg" alt="馬酔木明朝 2.007 の嗀" width="42" height="42"> | 変更なし |
| [嗀 `U+FA0D`](glyph-records/06.md#ufa0d) | 未収録 | <img src="glyph-records/forms/fa0d.svg" alt="馬酔木明朝 2.007 の嗀" width="42" height="42"> | 変更なし |
| [犕 `U+7295`](glyph-records/06.md#u7295) | <img src="glyph-records/forms/7295-seiji.svg" alt="一点明朝正字の犕" width="42" height="42"> | <img src="glyph-records/forms/7295.svg" alt="馬酔木明朝 2.007 の犕" width="42" height="42"> | 変更なし |
| [犕 `U+2F925`](glyph-records/06.md#u2f925) | 未収録 | <img src="glyph-records/forms/2f925.svg" alt="馬酔木明朝 2.007 の犕" width="42" height="42"> | 変更なし |
| [蔖 `U+8516`](glyph-records/06.md#u8516) | <img src="glyph-records/forms/8516-seiji.svg" alt="一点明朝正字の蔖" width="42" height="42"> | <img src="glyph-records/forms/8516.svg" alt="馬酔木明朝 2.007 の蔖" width="42" height="42"> | 変更なし |
| [蔖 `U+2F9AA`](glyph-records/06.md#u2f9aa) | 未収録 | <img src="glyph-records/forms/2f9aa.svg" alt="馬酔木明朝 2.007 の蔖" width="42" height="42"> | 変更なし |
| [醙 `U+9199`](glyph-records/06.md#u9199) | <img src="glyph-records/forms/9199-seiji.svg" alt="一点明朝正字の醙" width="42" height="42"> | <img src="glyph-records/forms/9199.svg" alt="馬酔木明朝 2.007 の醙" width="42" height="42"> | 変更なし |
| [醙 `U+FAC4`](glyph-records/06.md#ufac4) | 未収録 | <img src="glyph-records/forms/fac4.svg" alt="馬酔木明朝 2.007 の醙" width="42" height="42"> | 変更なし |
| [㛼 `U+36FC`](glyph-records/06.md#u36fc) | <img src="glyph-records/forms/36fc-seiji.svg" alt="一点明朝正字の㛼" width="42" height="42"> | <img src="glyph-records/forms/36fc.svg" alt="馬酔木明朝 2.007 の㛼" width="42" height="42"> | 変更なし |
| [㛼 `U+2F868`](glyph-records/06.md#u2f868) | 未収録 | <img src="glyph-records/forms/2f868.svg" alt="馬酔木明朝 2.007 の㛼" width="42" height="42"> | 変更なし |
| [㞁 `U+3781`](glyph-records/06.md#u3781) | <img src="glyph-records/forms/3781-seiji.svg" alt="一点明朝正字の㞁" width="42" height="42"> | <img src="glyph-records/forms/3781.svg" alt="馬酔木明朝 2.007 の㞁" width="42" height="42"> | 変更なし |
| [㞁 `U+2F876`](glyph-records/06.md#u2f876) | 未収録 | <img src="glyph-records/forms/2f876.svg" alt="馬酔木明朝 2.007 の㞁" width="42" height="42"> | 変更なし |
| [䑫 `U+446B`](glyph-records/06.md#u446b) | <img src="glyph-records/forms/446b-seiji.svg" alt="一点明朝正字の䑫" width="42" height="42"> | <img src="glyph-records/forms/446b.svg" alt="馬酔木明朝 2.007 の䑫" width="42" height="42"> | 変更なし |
| [䑫 `U+2F98E`](glyph-records/06.md#u2f98e) | 未収録 | <img src="glyph-records/forms/2f98e.svg" alt="馬酔木明朝 2.007 の䑫" width="42" height="42"> | 変更なし |
| [䘵 `U+4635`](glyph-records/06.md#u4635) | <img src="glyph-records/forms/4635-seiji.svg" alt="一点明朝正字の䘵" width="42" height="42"> | <img src="glyph-records/forms/4635.svg" alt="馬酔木明朝 2.007 の䘵" width="42" height="42"> | 変更なし |
| [䘵 `U+2F9C8`](glyph-records/06.md#u2f9c8) | 未収録 | <img src="glyph-records/forms/2f9c8.svg" alt="馬酔木明朝 2.007 の䘵" width="42" height="42"> | 変更なし |
| [䛇 `U+46C7`](glyph-records/06.md#u46c7) | <img src="glyph-records/forms/46c7-seiji.svg" alt="一点明朝正字の䛇" width="42" height="42"> | <img src="glyph-records/forms/46c7.svg" alt="馬酔木明朝 2.007 の䛇" width="42" height="42"> | 変更なし |
| [䛇 `U+2F9CE`](glyph-records/06.md#u2f9ce) | 未収録 | <img src="glyph-records/forms/2f9ce.svg" alt="馬酔木明朝 2.007 の䛇" width="42" height="42"> | 変更なし |
| [䀈 `U+4008`](glyph-records/06.md#u4008) | <img src="glyph-records/forms/4008-seiji.svg" alt="一点明朝正字の䀈" width="42" height="42"> | <img src="glyph-records/forms/4008.svg" alt="馬酔木明朝 2.007 の䀈" width="42" height="42"> | 変更なし |
| [䀈 `U+2F93F`](glyph-records/06.md#u2f93f) | 未収録 | <img src="glyph-records/forms/2f93f.svg" alt="馬酔木明朝 2.007 の䀈" width="42" height="42"> | 変更なし |

[続けて読む　07](glyph-records/07.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [䀘 `U+4018`](glyph-records/07.md#u4018) | <img src="glyph-records/forms/4018-seiji.svg" alt="一点明朝正字の䀘" width="42" height="42"> | <img src="glyph-records/forms/4018.svg" alt="馬酔木明朝 2.007 の䀘" width="42" height="42"> | 変更なし |
| [䀘 `U+FAD3`](glyph-records/07.md#ufad3) | 未収録 | <img src="glyph-records/forms/fad3.svg" alt="馬酔木明朝 2.007 の䀘" width="42" height="42"> | 変更なし |
| [𤜵 `U+24735`](glyph-records/07.md#u24735) | <img src="glyph-records/forms/24735-seiji.svg" alt="一点明朝正字の𤜵" width="42" height="42"> | <img src="glyph-records/forms/24735.svg" alt="馬酔木明朝 2.007 の𤜵" width="42" height="42"> | 変更なし |
| [𤜵 `U+2F926`](glyph-records/07.md#u2f926) | 未収録 | <img src="glyph-records/forms/2f926.svg" alt="馬酔木明朝 2.007 の𤜵" width="42" height="42"> | 変更なし |
| [䗗 `U+45D7`](glyph-records/07.md#u45d7) | <img src="glyph-records/forms/45d7-seiji.svg" alt="一点明朝正字の䗗" width="42" height="42"> | <img src="glyph-records/forms/45d7.svg" alt="馬酔木明朝 2.007 の䗗" width="42" height="42"> | 変更なし |
| [䗗 `U+2F9BF`](glyph-records/07.md#u2f9bf) | 未収録 | <img src="glyph-records/forms/2f9bf.svg" alt="馬酔木明朝 2.007 の䗗" width="42" height="42"> | 変更なし |
| [𥳐 `U+FAD6`](glyph-records/07.md#ufad6) | 未収録 | <img src="glyph-records/forms/fad6.svg" alt="馬酔木明朝 2.007 の𥳐" width="42" height="42"> | 変更なし |
| [𥳐 `U+25CD0`](glyph-records/07.md#u25cd0) | <img src="glyph-records/forms/25cd0-seiji.svg" alt="一点明朝正字の𥳐" width="42" height="42"> | <img src="glyph-records/forms/25cd0.svg" alt="馬酔木明朝 2.007 の𥳐" width="42" height="42"> | 変更なし |
| [𩈚 `U+2921A`](glyph-records/07.md#u2921a) | <img src="glyph-records/forms/2921a-seiji.svg" alt="一点明朝正字の𩈚" width="42" height="42"> | <img src="glyph-records/forms/2921a.svg" alt="馬酔木明朝 2.007 の𩈚" width="42" height="42"> | 変更なし |
| [𩈚 `U+2F9F7`](glyph-records/07.md#u2f9f7) | 未収録 | <img src="glyph-records/forms/2f9f7.svg" alt="馬酔木明朝 2.007 の𩈚" width="42" height="42"> | 変更なし |
| [𣴞 `U+23D1E`](glyph-records/07.md#u23d1e) | <img src="glyph-records/forms/23d1e-seiji.svg" alt="一点明朝正字の𣴞" width="42" height="42"> | <img src="glyph-records/forms/23d1e.svg" alt="馬酔木明朝 2.007 の𣴞" width="42" height="42"> | 変更なし |
| [𣴞 `U+2F906`](glyph-records/07.md#u2f906) | 未収録 | <img src="glyph-records/forms/2f906.svg" alt="馬酔木明朝 2.007 の𣴞" width="42" height="42"> | 変更なし |
| [𥛅 `U+256C5`](glyph-records/07.md#u256c5) | <img src="glyph-records/forms/256c5-seiji.svg" alt="一点明朝正字の𥛅" width="42" height="42"> | <img src="glyph-records/forms/256c5.svg" alt="馬酔木明朝 2.007 の𥛅" width="42" height="42"> | 変更なし |
| [𥛅 `U+2F955`](glyph-records/07.md#u2f955) | 未収録 | <img src="glyph-records/forms/2f955.svg" alt="馬酔木明朝 2.007 の𥛅" width="42" height="42"> | 変更なし |
| [𩖶 `U+295B6`](glyph-records/07.md#u295b6) | <img src="glyph-records/forms/295b6-seiji.svg" alt="一点明朝正字の𩖶" width="42" height="42"> | <img src="glyph-records/forms/295b6.svg" alt="馬酔木明朝 2.007 の𩖶" width="42" height="42"> | 変更なし |
| [𩖶 `U+2FA01`](glyph-records/07.md#u2fa01) | 未収録 | <img src="glyph-records/forms/2fa01.svg" alt="馬酔木明朝 2.007 の𩖶" width="42" height="42"> | 変更なし |
| [𦵫 `U+26D6B`](glyph-records/07.md#u26d6b) | <img src="glyph-records/forms/26d6b-seiji.svg" alt="一点明朝正字の𦵫" width="42" height="42"> | <img src="glyph-records/forms/26d6b.svg" alt="馬酔木明朝 2.007 の𦵫" width="42" height="42"> | 変更なし |
| [𦵫 `U+2F9A5`](glyph-records/07.md#u2f9a5) | 未収録 | <img src="glyph-records/forms/2f9a5.svg" alt="馬酔木明朝 2.007 の𦵫" width="42" height="42"> | 変更なし |
| [𪃎 `U+2A0CE`](glyph-records/07.md#u2a0ce) | <img src="glyph-records/forms/2a0ce-seiji.svg" alt="一点明朝正字の𪃎" width="42" height="42"> | <img src="glyph-records/forms/2a0ce.svg" alt="馬酔木明朝 2.007 の𪃎" width="42" height="42"> | 変更なし |
| [𪃎 `U+2FA10`](glyph-records/07.md#u2fa10) | 未収録 | <img src="glyph-records/forms/2fa10.svg" alt="馬酔木明朝 2.007 の𪃎" width="42" height="42"> | 変更なし |

[続けて読む　08](glyph-records/08.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [幩 `U+5E69`](glyph-records/08.md#u5e69) | <img src="glyph-records/forms/5e69-seiji.svg" alt="一点明朝正字の幩" width="42" height="42"> | <img src="glyph-records/forms/5e69.svg" alt="馬酔木明朝 2.007 の幩" width="42" height="42"> | 変更なし |
| [幩 `U+2F887`](glyph-records/08.md#u2f887) | 未収録 | <img src="glyph-records/forms/2f887.svg" alt="馬酔木明朝 2.007 の幩" width="42" height="42"> | 変更なし |
| [摷 `U+6477`](glyph-records/08.md#u6477) | <img src="glyph-records/forms/6477-seiji.svg" alt="一点明朝正字の摷" width="42" height="42"> | <img src="glyph-records/forms/6477.svg" alt="馬酔木明朝 2.007 の摷" width="42" height="42"> | 変更なし |
| [摷 `U+2F8C6`](glyph-records/08.md#u2f8c6) | 未収録 | <img src="glyph-records/forms/2f8c6.svg" alt="馬酔木明朝 2.007 の摷" width="42" height="42"> | 変更なし |
| [䈂 `U+4202`](glyph-records/08.md#u4202) | <img src="glyph-records/forms/4202-seiji.svg" alt="一点明朝正字の䈂" width="42" height="42"> | <img src="glyph-records/forms/4202.svg" alt="馬酔木明朝 2.007 の䈂" width="42" height="42"> | 変更なし |
| [䈂 `U+2F960`](glyph-records/08.md#u2f960) | 未収録 | <img src="glyph-records/forms/2f960.svg" alt="馬酔木明朝 2.007 の䈂" width="42" height="42"> | 変更なし |
| [㶖 `U+3D96`](glyph-records/08.md#u3d96) | <img src="glyph-records/forms/3d96-seiji.svg" alt="一点明朝正字の㶖" width="42" height="42"> | <img src="glyph-records/forms/3d96.svg" alt="馬酔木明朝 2.007 の㶖" width="42" height="42"> | 変更なし |
| [㶖 `U+2F916`](glyph-records/08.md#u2f916) | 未収録 | <img src="glyph-records/forms/2f916.svg" alt="馬酔木明朝 2.007 の㶖" width="42" height="42"> | 変更なし |
| [䌴 `U+4334`](glyph-records/08.md#u4334) | <img src="glyph-records/forms/4334-seiji.svg" alt="一点明朝正字の䌴" width="42" height="42"> | <img src="glyph-records/forms/4334.svg" alt="馬酔木明朝 2.007 の䌴" width="42" height="42"> | 変更なし |
| [䌴 `U+2F971`](glyph-records/08.md#u2f971) | 未収録 | <img src="glyph-records/forms/2f971.svg" alt="馬酔木明朝 2.007 の䌴" width="42" height="42"> | 変更なし |
| [䩶 `U+4A76`](glyph-records/08.md#u4a76) | <img src="glyph-records/forms/4a76-seiji.svg" alt="一点明朝正字の䩶" width="42" height="42"> | <img src="glyph-records/forms/4a76.svg" alt="馬酔木明朝 2.007 の䩶" width="42" height="42"> | 変更なし |
| [䩶 `U+2F9F9`](glyph-records/08.md#u2f9f9) | 未収録 | <img src="glyph-records/forms/2f9f9.svg" alt="馬酔木明朝 2.007 の䩶" width="42" height="42"> | 変更なし |
| [𪎒 `U+2A392`](glyph-records/08.md#u2a392) | <img src="glyph-records/forms/2a392-seiji.svg" alt="一点明朝正字の𪎒" width="42" height="42"> | <img src="glyph-records/forms/2a392.svg" alt="馬酔木明朝 2.007 の𪎒" width="42" height="42"> | 変更なし |
| [𪎒 `U+2F88F`](glyph-records/08.md#u2f88f) | 未収録 | <img src="glyph-records/forms/2f88f.svg" alt="馬酔木明朝 2.007 の𪎒" width="42" height="42"> | 変更なし |
| [𡬘 `U+21B18`](glyph-records/08.md#u21b18) | <img src="glyph-records/forms/21b18-seiji.svg" alt="一点明朝正字の𡬘" width="42" height="42"> | <img src="glyph-records/forms/21b18.svg" alt="馬酔木明朝 2.007 の𡬘" width="42" height="42"> | 変更なし |
| [𡬘 `U+2F871`](glyph-records/08.md#u2f871) | 未収録 | <img src="glyph-records/forms/2f871.svg" alt="馬酔木明朝 2.007 の𡬘" width="42" height="42"> | 変更なし |
| [䵖 `U+4D56`](glyph-records/08.md#u4d56) | <img src="glyph-records/forms/4d56-seiji.svg" alt="一点明朝正字の䵖" width="42" height="42"> | <img src="glyph-records/forms/4d56.svg" alt="馬酔木明朝 2.007 の䵖" width="42" height="42"> | 変更なし |
| [䵖 `U+2FA16`](glyph-records/08.md#u2fa16) | 未収録 | <img src="glyph-records/forms/2fa16.svg" alt="馬酔木明朝 2.007 の䵖" width="42" height="42"> | 変更なし |
| [㱎 `U+3C4E`](glyph-records/08.md#u3c4e) | <img src="glyph-records/forms/3c4e-seiji.svg" alt="一点明朝正字の㱎" width="42" height="42"> | <img src="glyph-records/forms/3c4e.svg" alt="馬酔木明朝 2.007 の㱎" width="42" height="42"> | 変更なし |
| [㱎 `U+2F8F2`](glyph-records/08.md#u2f8f2) | 未収録 | <img src="glyph-records/forms/2f8f2.svg" alt="馬酔木明朝 2.007 の㱎" width="42" height="42"> | 変更なし |

[続けて読む　09](glyph-records/09.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [雃 `U+96C3`](glyph-records/09.md#u96c3) | <img src="glyph-records/forms/96c3-seiji.svg" alt="一点明朝正字の雃" width="42" height="42"> | <img src="glyph-records/forms/96c3.svg" alt="馬酔木明朝 2.007 の雃" width="42" height="42"> | 変更なし |
| [雃 `U+2F9F3`](glyph-records/09.md#u2f9f3) | 未収録 | <img src="glyph-records/forms/2f9f3.svg" alt="馬酔木明朝 2.007 の雃" width="42" height="42"> | 変更なし |
| [鳽 `U+9CFD`](glyph-records/09.md#u9cfd) | <img src="glyph-records/forms/9cfd-seiji.svg" alt="一点明朝正字の鳽" width="42" height="42"> | <img src="glyph-records/forms/9cfd.svg" alt="馬酔木明朝 2.007 の鳽" width="42" height="42"> | 変更なし |
| [鳽 `U+2FA0C`](glyph-records/09.md#u2fa0c) | 未収録 | <img src="glyph-records/forms/2fa0c.svg" alt="馬酔木明朝 2.007 の鳽" width="42" height="42"> | 変更なし |
| [菧 `U+83E7`](glyph-records/09.md#u83e7) | <img src="glyph-records/forms/83e7-seiji.svg" alt="一点明朝正字の菧" width="42" height="42"> | <img src="glyph-records/forms/83e7.svg" alt="馬酔木明朝 2.007 の菧" width="42" height="42"> | 変更なし |
| [菧 `U+2F99E`](glyph-records/09.md#u2f99e) | 未収録 | <img src="glyph-records/forms/2f99e.svg" alt="馬酔木明朝 2.007 の菧" width="42" height="42"> | 変更なし |
| [灷 `U+7077`](glyph-records/09.md#u7077) | <img src="glyph-records/forms/7077-seiji.svg" alt="一点明朝正字の灷" width="42" height="42"> | <img src="glyph-records/forms/7077.svg" alt="馬酔木明朝 2.007 の灷" width="42" height="42"> | 変更なし |
| [灷 `U+2F919`](glyph-records/09.md#u2f919) | 未収録 | <img src="glyph-records/forms/2f919.svg" alt="馬酔木明朝 2.007 の灷" width="42" height="42"> | 変更なし |
| [扝 `U+625D`](glyph-records/09.md#u625d) | <img src="glyph-records/forms/625d-seiji.svg" alt="一点明朝正字の扝" width="42" height="42"> | <img src="glyph-records/forms/625d.svg" alt="馬酔木明朝 2.007 の扝" width="42" height="42"> | 変更なし |
| [扝 `U+2F8B4`](glyph-records/09.md#u2f8b4) | 未収録 | <img src="glyph-records/forms/2f8b4.svg" alt="馬酔木明朝 2.007 の扝" width="42" height="42"> | 変更なし |
| [𧻓 `U+FAD7`](glyph-records/09.md#ufad7) | 未収録 | <img src="glyph-records/forms/fad7.svg" alt="馬酔木明朝 2.007 の𧻓" width="42" height="42"> | 変更なし |
| [𧻓 `U+27ED3`](glyph-records/09.md#u27ed3) | <img src="glyph-records/forms/27ed3-seiji.svg" alt="一点明朝正字の𧻓" width="42" height="42"> | <img src="glyph-records/forms/27ed3.svg" alt="馬酔木明朝 2.007 の𧻓" width="42" height="42"> | 変更なし |
| [㣣 `U+38E3`](glyph-records/09.md#u38e3) | <img src="glyph-records/forms/38e3-seiji.svg" alt="一点明朝正字の㣣" width="42" height="42"> | <img src="glyph-records/forms/38e3.svg" alt="馬酔木明朝 2.007 の㣣" width="42" height="42"> | 変更なし |
| [㣣 `U+2F89B`](glyph-records/09.md#u2f89b) | 未収録 | <img src="glyph-records/forms/2f89b.svg" alt="馬酔木明朝 2.007 の㣣" width="42" height="42"> | 変更なし |
| [𡚨 `U+216A8`](glyph-records/09.md#u216a8) | <img src="glyph-records/forms/216a8-seiji.svg" alt="一点明朝正字の𡚨" width="42" height="42"> | <img src="glyph-records/forms/216a8.svg" alt="馬酔木明朝 2.007 の𡚨" width="42" height="42"> | 変更なし |
| [𡚨 `U+2F860`](glyph-records/09.md#u2f860) | 未収録 | <img src="glyph-records/forms/2f860.svg" alt="馬酔木明朝 2.007 の𡚨" width="42" height="42"> | 変更なし |
| [𣻑 `U+23ED1`](glyph-records/09.md#u23ed1) | <img src="glyph-records/forms/23ed1-seiji.svg" alt="一点明朝正字の𣻑" width="42" height="42"> | <img src="glyph-records/forms/23ed1.svg" alt="馬酔木明朝 2.007 の𣻑" width="42" height="42"> | 変更なし |
| [𣻑 `U+2F90D`](glyph-records/09.md#u2f90d) | 未収録 | <img src="glyph-records/forms/2f90d.svg" alt="馬酔木明朝 2.007 の𣻑" width="42" height="42"> | 変更なし |
| [𢛔 `U+226D4`](glyph-records/09.md#u226d4) | <img src="glyph-records/forms/226d4-seiji.svg" alt="一点明朝正字の𢛔" width="42" height="42"> | <img src="glyph-records/forms/226d4.svg" alt="馬酔木明朝 2.007 の𢛔" width="42" height="42"> | 変更なし |
| [𢛔 `U+2F8A4`](glyph-records/09.md#u2f8a4) | 未収録 | <img src="glyph-records/forms/2f8a4.svg" alt="馬酔木明朝 2.007 の𢛔" width="42" height="42"> | 変更なし |

[続けて読む　10](glyph-records/10.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [㿼 `U+3FFC`](glyph-records/10.md#u3ffc) | <img src="glyph-records/forms/3ffc-seiji.svg" alt="一点明朝正字の㿼" width="42" height="42"> | <img src="glyph-records/forms/3ffc.svg" alt="馬酔木明朝 2.007 の㿼" width="42" height="42"> | 変更なし |
| [㿼 `U+2F93E`](glyph-records/10.md#u2f93e) | 未収録 | <img src="glyph-records/forms/2f93e.svg" alt="馬酔木明朝 2.007 の㿼" width="42" height="42"> | 変更なし |
| [𧙧 `U+27667`](glyph-records/10.md#u27667) | <img src="glyph-records/forms/27667-seiji.svg" alt="一点明朝正字の𧙧" width="42" height="42"> | <img src="glyph-records/forms/27667.svg" alt="馬酔木明朝 2.007 の𧙧" width="42" height="42"> | 変更なし |
| [𧙧 `U+2F9C5`](glyph-records/10.md#u2f9c5) | 未収録 | <img src="glyph-records/forms/2f9c5.svg" alt="馬酔木明朝 2.007 の𧙧" width="42" height="42"> | 変更なし |
| [𩒖 `U+29496`](glyph-records/10.md#u29496) | <img src="glyph-records/forms/29496-seiji.svg" alt="一点明朝正字の𩒖" width="42" height="42"> | <img src="glyph-records/forms/29496.svg" alt="馬酔木明朝 2.007 の𩒖" width="42" height="42"> | 変更なし |
| [𩒖 `U+2F9FD`](glyph-records/10.md#u2f9fd) | 未収録 | <img src="glyph-records/forms/2f9fd.svg" alt="馬酔木明朝 2.007 の𩒖" width="42" height="42"> | 変更なし |
| [㡼 `U+387C`](glyph-records/10.md#u387c) | <img src="glyph-records/forms/387c-seiji.svg" alt="一点明朝正字の㡼" width="42" height="42"> | <img src="glyph-records/forms/387c.svg" alt="馬酔木明朝 2.007 の㡼" width="42" height="42"> | 変更なし |
| [㡼 `U+2F88A`](glyph-records/10.md#u2f88a) | 未収録 | <img src="glyph-records/forms/2f88a.svg" alt="馬酔木明朝 2.007 の㡼" width="42" height="42"> | 変更なし |
| [䈧 `U+4227`](glyph-records/10.md#u4227) | <img src="glyph-records/forms/4227-seiji.svg" alt="一点明朝正字の䈧" width="42" height="42"> | <img src="glyph-records/forms/4227.svg" alt="馬酔木明朝 2.007 の䈧" width="42" height="42"> | 変更なし |
| [䈧 `U+2F964`](glyph-records/10.md#u2f964) | 未収録 | <img src="glyph-records/forms/2f964.svg" alt="馬酔木明朝 2.007 の䈧" width="42" height="42"> | 変更なし |
| [𧃒 `U+270D2`](glyph-records/10.md#u270d2) | <img src="glyph-records/forms/270d2-seiji.svg" alt="一点明朝正字の𧃒" width="42" height="42"> | <img src="glyph-records/forms/270d2.svg" alt="馬酔木明朝 2.007 の𧃒" width="42" height="42"> | 変更なし |
| [𧃒 `U+2F9B1`](glyph-records/10.md#u2f9b1) | 未収録 | <img src="glyph-records/forms/2f9b1.svg" alt="馬酔木明朝 2.007 の𧃒" width="42" height="42"> | 変更なし |
| [𪄅 `U+2A105`](glyph-records/10.md#u2a105) | <img src="glyph-records/forms/2a105-seiji.svg" alt="一点明朝正字の𪄅" width="42" height="42"> | <img src="glyph-records/forms/2a105.svg" alt="馬酔木明朝 2.007 の𪄅" width="42" height="42"> | 変更なし |
| [𪄅 `U+2FA12`](glyph-records/10.md#u2fa12) | 未収録 | <img src="glyph-records/forms/2fa12.svg" alt="馬酔木明朝 2.007 の𪄅" width="42" height="42"> | 変更なし |
| [忹 `U+5FF9`](glyph-records/10.md#u5ff9) | <img src="glyph-records/forms/5ff9-seiji.svg" alt="一点明朝正字の忹" width="42" height="42"> | <img src="glyph-records/forms/5ff9.svg" alt="馬酔木明朝 2.007 の忹" width="42" height="42"> | 変更なし |
| [忹 `U+2F89F`](glyph-records/10.md#u2f89f) | 未収録 | <img src="glyph-records/forms/2f89f.svg" alt="馬酔木明朝 2.007 の忹" width="42" height="42"> | 変更なし |
| [𢆟 `U+2219F`](glyph-records/10.md#u2219f) | <img src="glyph-records/forms/2219f-seiji.svg" alt="一点明朝正字の𢆟" width="42" height="42"> | <img src="glyph-records/forms/2219f.svg" alt="馬酔木明朝 2.007 の𢆟" width="42" height="42"> | 変更なし |
| [𢆟 `U+2F939`](glyph-records/10.md#u2f939) | 未収録 | <img src="glyph-records/forms/2f939.svg" alt="馬酔木明朝 2.007 の𢆟" width="42" height="42"> | 変更なし |
| [𤲒 `U+24C92`](glyph-records/10.md#u24c92) | <img src="glyph-records/forms/24c92-seiji.svg" alt="一点明朝正字の𤲒" width="42" height="42"> | <img src="glyph-records/forms/24c92.svg" alt="馬酔木明朝 2.007 の𤲒" width="42" height="42"> | <img src="glyph-records/forms/24c92-next.svg" alt="𤲒の2.008の字形" width="42" height="42"> |
| [𤲒 `U+2F937`](glyph-records/10.md#u2f937) | 未収録 | <img src="glyph-records/forms/2f937.svg" alt="馬酔木明朝 2.007 の𤲒" width="42" height="42"> | <img src="glyph-records/forms/24c92-next.svg" alt="𤲒の2.008の字形" width="42" height="42"> |

[続けて読む　11](glyph-records/11.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [怰 `U+6030`](glyph-records/11.md#u6030) | <img src="glyph-records/forms/6030-seiji.svg" alt="一点明朝正字の怰" width="42" height="42"> | <img src="glyph-records/forms/6030.svg" alt="馬酔木明朝 2.007 の怰" width="42" height="42"> | 変更なし |
| [樎 `U+6A0E`](glyph-records/11.md#u6a0e) | <img src="glyph-records/forms/6a0e-seiji.svg" alt="一点明朝正字の樎" width="42" height="42"> | <img src="glyph-records/forms/6a0e.svg" alt="馬酔木明朝 2.007 の樎" width="42" height="42"> | 変更なし |
| [䶕 `U+4D95`](glyph-records/11.md#u4d95) | <img src="glyph-records/forms/4d95-seiji.svg" alt="一点明朝正字の䶕" width="42" height="42"> | <img src="glyph-records/forms/4d95.svg" alt="馬酔木明朝 2.007 の䶕" width="42" height="42"> | 変更なし |
| [燩 `U+71E9`](glyph-records/11.md#u71e9) | <img src="glyph-records/forms/71e9-seiji.svg" alt="一点明朝正字の燩" width="42" height="42"> | <img src="glyph-records/forms/71e9.svg" alt="馬酔木明朝 2.007 の燩" width="42" height="42"> | 変更なし |
| [䤶 `U+4936`](glyph-records/11.md#u4936) | <img src="glyph-records/forms/4936-seiji.svg" alt="一点明朝正字の䤶" width="42" height="42"> | <img src="glyph-records/forms/4936.svg" alt="馬酔木明朝 2.007 の䤶" width="42" height="42"> | 変更なし |
| [䚧 `U+46A7`](glyph-records/11.md#u46a7) | <img src="glyph-records/forms/46a7-seiji.svg" alt="一点明朝正字の䚧" width="42" height="42"> | <img src="glyph-records/forms/46a7.svg" alt="馬酔木明朝 2.007 の䚧" width="42" height="42"> | 変更なし |
| [黅 `U+9EC5`](glyph-records/11.md#u9ec5) | <img src="glyph-records/forms/9ec5-seiji.svg" alt="一点明朝正字の黅" width="42" height="42"> | <img src="glyph-records/forms/9ec5.svg" alt="馬酔木明朝 2.007 の黅" width="42" height="42"> | 変更なし |
| [㧓 `U+39D3`](glyph-records/11.md#u39d3) | <img src="glyph-records/forms/39d3-seiji.svg" alt="一点明朝正字の㧓" width="42" height="42"> | <img src="glyph-records/forms/39d3.svg" alt="馬酔木明朝 2.007 の㧓" width="42" height="42"> | 変更なし |
| [䟜 `U+47DC`](glyph-records/11.md#u47dc) | <img src="glyph-records/forms/47dc-seiji.svg" alt="一点明朝正字の䟜" width="42" height="42"> | <img src="glyph-records/forms/47dc.svg" alt="馬酔木明朝 2.007 の䟜" width="42" height="42"> | 変更なし |
| [蛪 `U+86EA`](glyph-records/11.md#u86ea) | <img src="glyph-records/forms/86ea-seiji.svg" alt="一点明朝正字の蛪" width="42" height="42"> | <img src="glyph-records/forms/86ea.svg" alt="馬酔木明朝 2.007 の蛪" width="42" height="42"> | 変更なし |

[続けて読む　12](glyph-records/12.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [㲓 `U+3C93`](glyph-records/12.md#u3c93) | <img src="glyph-records/forms/3c93-seiji.svg" alt="一点明朝正字の㲓" width="42" height="42"> | <img src="glyph-records/forms/3c93.svg" alt="馬酔木明朝 2.007 の㲓" width="42" height="42"> | 変更なし |
| [麣 `U+9EA3`](glyph-records/12.md#u9ea3) | <img src="glyph-records/forms/9ea3-seiji.svg" alt="一点明朝正字の麣" width="42" height="42"> | <img src="glyph-records/forms/9ea3.svg" alt="馬酔木明朝 2.007 の麣" width="42" height="42"> | 変更なし |
| [𣅡 `U+23161`](glyph-records/12.md#u23161) | <img src="glyph-records/forms/23161-seiji.svg" alt="一点明朝正字の𣅡" width="42" height="42"> | <img src="glyph-records/forms/23161.svg" alt="馬酔木明朝 2.007 の𣅡" width="42" height="42"> | <img src="glyph-records/forms/23161-next.svg" alt="𣅡の2.008の字形" width="42" height="42"> |
| [𩖼 `U+295BC`](glyph-records/12.md#u295bc) | <img src="glyph-records/forms/295bc-seiji.svg" alt="一点明朝正字の𩖼" width="42" height="42"> | <img src="glyph-records/forms/295bc.svg" alt="馬酔木明朝 2.007 の𩖼" width="42" height="42"> | 変更なし |
| [槄 `U+69C4`](glyph-records/12.md#u69c4) | <img src="glyph-records/forms/69c4-seiji.svg" alt="一点明朝正字の槄" width="42" height="42"> | <img src="glyph-records/forms/69c4.svg" alt="馬酔木明朝 2.007 の槄" width="42" height="42"> | 変更なし |
| [𪃈 `U+2A0C8`](glyph-records/12.md#u2a0c8) | <img src="glyph-records/forms/2a0c8-seiji.svg" alt="一点明朝正字の𪃈" width="42" height="42"> | <img src="glyph-records/forms/2a0c8.svg" alt="馬酔木明朝 2.007 の𪃈" width="42" height="42"> | 変更なし |
| [抇 `U+6287`](glyph-records/12.md#u6287) | <img src="glyph-records/forms/6287-seiji.svg" alt="一点明朝正字の抇" width="42" height="42"> | <img src="glyph-records/forms/6287.svg" alt="馬酔木明朝 2.007 の抇" width="42" height="42"> | 変更なし |
| [犿 `U+72BF`](glyph-records/12.md#u72bf) | <img src="glyph-records/forms/72bf-seiji.svg" alt="一点明朝正字の犿" width="42" height="42"> | <img src="glyph-records/forms/72bf.svg" alt="馬酔木明朝 2.007 の犿" width="42" height="42"> | 変更なし |
| [蹚 `U+8E5A`](glyph-records/12.md#u8e5a) | <img src="glyph-records/forms/8e5a-seiji.svg" alt="一点明朝正字の蹚" width="42" height="42"> | <img src="glyph-records/forms/8e5a.svg" alt="馬酔木明朝 2.007 の蹚" width="42" height="42"> | 変更なし |
| [䖧 `U+45A7`](glyph-records/12.md#u45a7) | <img src="glyph-records/forms/45a7-seiji.svg" alt="一点明朝正字の䖧" width="42" height="42"> | <img src="glyph-records/forms/45a7.svg" alt="馬酔木明朝 2.007 の䖧" width="42" height="42"> | 変更なし |

[続けて読む　13](glyph-records/13.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [𠽰 `U+20F70`](glyph-records/13.md#u20f70) | <img src="glyph-records/forms/20f70-seiji.svg" alt="一点明朝正字の𠽰" width="42" height="42"> | <img src="glyph-records/forms/20f70.svg" alt="馬酔木明朝 2.007 の𠽰" width="42" height="42"> | 変更なし |
| [𢙾 `U+2267E`](glyph-records/13.md#u2267e) | <img src="glyph-records/forms/2267e-seiji.svg" alt="一点明朝正字の𢙾" width="42" height="42"> | <img src="glyph-records/forms/2267e.svg" alt="馬酔木明朝 2.007 の𢙾" width="42" height="42"> | 変更なし |
| [𢤱 `U+22931`](glyph-records/13.md#u22931) | <img src="glyph-records/forms/22931-seiji.svg" alt="一点明朝正字の𢤱" width="42" height="42"> | <img src="glyph-records/forms/22931.svg" alt="馬酔木明朝 2.007 の𢤱" width="42" height="42"> | 変更なし |
| [𤠫 `U+2482B`](glyph-records/13.md#u2482b) | <img src="glyph-records/forms/2482b-seiji.svg" alt="一点明朝正字の𤠫" width="42" height="42"> | <img src="glyph-records/forms/2482b.svg" alt="馬酔木明朝 2.007 の𤠫" width="42" height="42"> | 変更なし |
| [𦣇 `U+268C7`](glyph-records/13.md#u268c7) | <img src="glyph-records/forms/268c7-seiji.svg" alt="一点明朝正字の𦣇" width="42" height="42"> | <img src="glyph-records/forms/268c7.svg" alt="馬酔木明朝 2.007 の𦣇" width="42" height="42"> | <img src="glyph-records/forms/268c7-next.svg" alt="𦣇の2.008の字形" width="42" height="42"> |
| [𧕇 `U+27547`](glyph-records/13.md#u27547) | <img src="glyph-records/forms/27547-seiji.svg" alt="一点明朝正字の𧕇" width="42" height="42"> | <img src="glyph-records/forms/27547.svg" alt="馬酔木明朝 2.007 の𧕇" width="42" height="42"> | 変更なし |
| [𨍏 `U+2834F`](glyph-records/13.md#u2834f) | <img src="glyph-records/forms/2834f-seiji.svg" alt="一点明朝正字の𨍏" width="42" height="42"> | <img src="glyph-records/forms/2834f.svg" alt="馬酔木明朝 2.007 の𨍏" width="42" height="42"> | 変更なし |
| [𩵩 `U+29D69`](glyph-records/13.md#u29d69) | <img src="glyph-records/forms/29d69-seiji.svg" alt="一点明朝正字の𩵩" width="42" height="42"> | <img src="glyph-records/forms/29d69.svg" alt="馬酔木明朝 2.007 の𩵩" width="42" height="42"> | 変更なし |
| [𩸀 `U+29E00`](glyph-records/13.md#u29e00) | <img src="glyph-records/forms/29e00-seiji.svg" alt="一点明朝正字の𩸀" width="42" height="42"> | <img src="glyph-records/forms/29e00.svg" alt="馬酔木明朝 2.007 の𩸀" width="42" height="42"> | 変更なし |
| [𪌈 `U+2A308`](glyph-records/13.md#u2a308) | <img src="glyph-records/forms/2a308-seiji.svg" alt="一点明朝正字の𪌈" width="42" height="42"> | <img src="glyph-records/forms/2a308.svg" alt="馬酔木明朝 2.007 の𪌈" width="42" height="42"> | 変更なし |

[続けて読む　14](glyph-records/14.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [䑜 `U+445C`](glyph-records/14.md#u445c) | <img src="glyph-records/forms/445c-seiji.svg" alt="一点明朝正字の䑜" width="42" height="42"> | <img src="glyph-records/forms/445c.svg" alt="馬酔木明朝 2.007 の䑜" width="42" height="42"> | 変更なし |
| [氕 `U+6C15`](glyph-records/14.md#u6c15) | <img src="glyph-records/forms/6c15-seiji.svg" alt="一点明朝正字の氕" width="42" height="42"> | <img src="glyph-records/forms/6c15.svg" alt="馬酔木明朝 2.007 の氕" width="42" height="42"> | 変更なし |
| [藧 `U+85E7`](glyph-records/14.md#u85e7) | <img src="glyph-records/forms/85e7-seiji.svg" alt="一点明朝正字の藧" width="42" height="42"> | <img src="glyph-records/forms/85e7.svg" alt="馬酔木明朝 2.007 の藧" width="42" height="42"> | 変更なし |
| [鮁 `U+9B81`](glyph-records/14.md#u9b81) | <img src="glyph-records/forms/9b81-seiji.svg" alt="一点明朝正字の鮁" width="42" height="42"> | <img src="glyph-records/forms/9b81.svg" alt="馬酔木明朝 2.007 の鮁" width="42" height="42"> | 変更なし |
| [𡄳 `U+21133`](glyph-records/14.md#u21133) | <img src="glyph-records/forms/21133-seiji.svg" alt="一点明朝正字の𡄳" width="42" height="42"> | <img src="glyph-records/forms/21133.svg" alt="馬酔木明朝 2.007 の𡄳" width="42" height="42"> | 変更なし |
| [𢇇 `U+221C7`](glyph-records/14.md#u221c7) | <img src="glyph-records/forms/221c7-seiji.svg" alt="一点明朝正字の𢇇" width="42" height="42"> | <img src="glyph-records/forms/221c7.svg" alt="馬酔木明朝 2.007 の𢇇" width="42" height="42"> | 変更なし |
| [𣖾 `U+235BE`](glyph-records/14.md#u235be) | <img src="glyph-records/forms/235be-seiji.svg" alt="一点明朝正字の𣖾" width="42" height="42"> | <img src="glyph-records/forms/235be.svg" alt="馬酔木明朝 2.007 の𣖾" width="42" height="42"> | 変更なし |
| [𥑎 `U+2544E`](glyph-records/14.md#u2544e) | <img src="glyph-records/forms/2544e-seiji.svg" alt="一点明朝正字の𥑎" width="42" height="42"> | <img src="glyph-records/forms/2544e.svg" alt="馬酔木明朝 2.007 の𥑎" width="42" height="42"> | 変更なし |
| [𨀥 `U+28025`](glyph-records/14.md#u28025) | <img src="glyph-records/forms/28025-seiji.svg" alt="一点明朝正字の𨀥" width="42" height="42"> | <img src="glyph-records/forms/28025.svg" alt="馬酔木明朝 2.007 の𨀥" width="42" height="42"> | 変更なし |
| [𪏆 `U+2A3C6`](glyph-records/14.md#u2a3c6) | <img src="glyph-records/forms/2a3c6-seiji.svg" alt="一点明朝正字の𪏆" width="42" height="42"> | <img src="glyph-records/forms/2a3c6.svg" alt="馬酔木明朝 2.007 の𪏆" width="42" height="42"> | 変更なし |

[続けて読む　15](glyph-records/15.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [㾾 `U+3FBE`](glyph-records/15.md#u3fbe) | <img src="glyph-records/forms/3fbe-seiji.svg" alt="一点明朝正字の㾾" width="42" height="42"> | <img src="glyph-records/forms/3fbe.svg" alt="馬酔木明朝 2.007 の㾾" width="42" height="42"> | 変更なし |
| [懚 `U+61DA`](glyph-records/15.md#u61da) | <img src="glyph-records/forms/61da-seiji.svg" alt="一点明朝正字の懚" width="42" height="42"> | <img src="glyph-records/forms/61da.svg" alt="馬酔木明朝 2.007 の懚" width="42" height="42"> | 変更なし |
| [挒 `U+6312`](glyph-records/15.md#u6312) | <img src="glyph-records/forms/6312-seiji.svg" alt="一点明朝正字の挒" width="42" height="42"> | <img src="glyph-records/forms/6312.svg" alt="馬酔木明朝 2.007 の挒" width="42" height="42"> | 変更なし |
| [祱 `U+7971`](glyph-records/15.md#u7971) | <img src="glyph-records/forms/7971-seiji.svg" alt="一点明朝正字の祱" width="42" height="42"> | <img src="glyph-records/forms/7971.svg" alt="馬酔木明朝 2.007 の祱" width="42" height="42"> | 変更なし |
| [𠧩 `U+209E9`](glyph-records/15.md#u209e9) | <img src="glyph-records/forms/209e9-seiji.svg" alt="一点明朝正字の𠧩" width="42" height="42"> | <img src="glyph-records/forms/209e9.svg" alt="馬酔木明朝 2.007 の𠧩" width="42" height="42"> | 変更なし |
| [𥔀 `U+25500`](glyph-records/15.md#u25500) | <img src="glyph-records/forms/25500-seiji.svg" alt="一点明朝正字の𥔀" width="42" height="42"> | <img src="glyph-records/forms/25500.svg" alt="馬酔木明朝 2.007 の𥔀" width="42" height="42"> | 変更なし |
| [𧤽 `U+2793D`](glyph-records/15.md#u2793d) | <img src="glyph-records/forms/2793d-seiji.svg" alt="一点明朝正字の𧤽" width="42" height="42"> | <img src="glyph-records/forms/2793d.svg" alt="馬酔木明朝 2.007 の𧤽" width="42" height="42"> | 変更なし |
| [㿠 `U+3FE0`](glyph-records/15.md#u3fe0) | <img src="glyph-records/forms/3fe0-seiji.svg" alt="一点明朝正字の㿠" width="42" height="42"> | <img src="glyph-records/forms/3fe0.svg" alt="馬酔木明朝 2.007 の㿠" width="42" height="42"> | 変更なし |
| [䤲 `U+4932`](glyph-records/15.md#u4932) | <img src="glyph-records/forms/4932-seiji.svg" alt="一点明朝正字の䤲" width="42" height="42"> | <img src="glyph-records/forms/4932.svg" alt="馬酔木明朝 2.007 の䤲" width="42" height="42"> | 変更なし |
| [膧 `U+81A7`](glyph-records/15.md#u81a7) | <img src="glyph-records/forms/81a7-seiji.svg" alt="一点明朝正字の膧" width="42" height="42"> | <img src="glyph-records/forms/81a7.svg" alt="馬酔木明朝 2.007 の膧" width="42" height="42"> | 変更なし |

[続けて読む　16](glyph-records/16.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [㹅 `U+3E45`](glyph-records/16.md#u3e45) | <img src="glyph-records/forms/3e45-seiji.svg" alt="一点明朝正字の㹅" width="42" height="42"> | <img src="glyph-records/forms/3e45.svg" alt="馬酔木明朝 2.007 の㹅" width="42" height="42"> | 変更なし |
| [䦧 `U+49A7`](glyph-records/16.md#u49a7) | <img src="glyph-records/forms/49a7-seiji.svg" alt="一点明朝正字の䦧" width="42" height="42"> | <img src="glyph-records/forms/49a7.svg" alt="馬酔木明朝 2.007 の䦧" width="42" height="42"> | 変更なし |
| [䨇 `U+4A07`](glyph-records/16.md#u4a07) | <img src="glyph-records/forms/4a07-seiji.svg" alt="一点明朝正字の䨇" width="42" height="42"> | <img src="glyph-records/forms/4a07.svg" alt="馬酔木明朝 2.007 の䨇" width="42" height="42"> | 変更なし |
| [橰 `U+6A70`](glyph-records/16.md#u6a70) | <img src="glyph-records/forms/6a70-seiji.svg" alt="一点明朝正字の橰" width="42" height="42"> | <img src="glyph-records/forms/6a70.svg" alt="馬酔木明朝 2.007 の橰" width="42" height="42"> | 変更なし |
| [溆 `U+6E86`](glyph-records/16.md#u6e86) | <img src="glyph-records/forms/6e86-seiji.svg" alt="一点明朝正字の溆" width="42" height="42"> | <img src="glyph-records/forms/6e86.svg" alt="馬酔木明朝 2.007 の溆" width="42" height="42"> | 変更なし |
| [蘝 `U+861D`](glyph-records/16.md#u861d) | <img src="glyph-records/forms/861d-seiji.svg" alt="一点明朝正字の蘝" width="42" height="42"> | <img src="glyph-records/forms/861d.svg" alt="馬酔木明朝 2.007 の蘝" width="42" height="42"> | 変更なし |
| [𡻋 `U+21ECB`](glyph-records/16.md#u21ecb) | <img src="glyph-records/forms/21ecb-seiji.svg" alt="一点明朝正字の𡻋" width="42" height="42"> | <img src="glyph-records/forms/21ecb.svg" alt="馬酔木明朝 2.007 の𡻋" width="42" height="42"> | 変更なし |
| [𤗉 `U+245C9`](glyph-records/16.md#u245c9) | <img src="glyph-records/forms/245c9-seiji.svg" alt="一点明朝正字の𤗉" width="42" height="42"> | <img src="glyph-records/forms/245c9.svg" alt="馬酔木明朝 2.007 の𤗉" width="42" height="42"> | 変更なし |
| [𤺨 `U+24EA8`](glyph-records/16.md#u24ea8) | <img src="glyph-records/forms/24ea8-seiji.svg" alt="一点明朝正字の𤺨" width="42" height="42"> | <img src="glyph-records/forms/24ea8.svg" alt="馬酔木明朝 2.007 の𤺨" width="42" height="42"> | 変更なし |
| [𪉩 `U+2A269`](glyph-records/16.md#u2a269) | <img src="glyph-records/forms/2a269-seiji.svg" alt="一点明朝正字の𪉩" width="42" height="42"> | <img src="glyph-records/forms/2a269.svg" alt="馬酔木明朝 2.007 の𪉩" width="42" height="42"> | 変更なし |

[続けて読む　17](glyph-records/17.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [㼛 `U+3F1B`](glyph-records/17.md#u3f1b) | <img src="glyph-records/forms/3f1b-seiji.svg" alt="一点明朝正字の㼛" width="42" height="42"> | <img src="glyph-records/forms/3f1b.svg" alt="馬酔木明朝 2.007 の㼛" width="42" height="42"> | 変更なし |
| [㼛 `U+2F933`](glyph-records/17.md#u2f933) | 未収録 | <img src="glyph-records/forms/2f933.svg" alt="馬酔木明朝 2.007 の㼛" width="42" height="42"> | 変更なし |
| [䂖 `U+4096`](glyph-records/17.md#u4096) | <img src="glyph-records/forms/4096-seiji.svg" alt="一点明朝正字の䂖" width="42" height="42"> | <img src="glyph-records/forms/4096.svg" alt="馬酔木明朝 2.007 の䂖" width="42" height="42"> | 変更なし |
| [䂖 `U+2F94C`](glyph-records/17.md#u2f94c) | 未収録 | <img src="glyph-records/forms/2f94c.svg" alt="馬酔木明朝 2.007 の䂖" width="42" height="42"> | 変更なし |
| [糣 `U+7CE3`](glyph-records/17.md#u7ce3) | <img src="glyph-records/forms/7ce3-seiji.svg" alt="一点明朝正字の糣" width="42" height="42"> | <img src="glyph-records/forms/7ce3.svg" alt="馬酔木明朝 2.007 の糣" width="42" height="42"> | 変更なし |
| [糣 `U+2F969`](glyph-records/17.md#u2f969) | 未収録 | <img src="glyph-records/forms/2f969.svg" alt="馬酔木明朝 2.007 の糣" width="42" height="42"> | 変更なし |
| [縂 `U+7E02`](glyph-records/17.md#u7e02) | <img src="glyph-records/forms/7e02-seiji.svg" alt="一点明朝正字の縂" width="42" height="42"> | <img src="glyph-records/forms/7e02.svg" alt="馬酔木明朝 2.007 の縂" width="42" height="42"> | 変更なし |
| [縂 `U+2F96F`](glyph-records/17.md#u2f96f) | 未収録 | <img src="glyph-records/forms/2f96f.svg" alt="馬酔木明朝 2.007 の縂" width="42" height="42"> | 変更なし |
| [𡧈 `U+219C8`](glyph-records/17.md#u219c8) | <img src="glyph-records/forms/219c8-seiji.svg" alt="一点明朝正字の𡧈" width="42" height="42"> | <img src="glyph-records/forms/219c8.svg" alt="馬酔木明朝 2.007 の𡧈" width="42" height="42"> | 変更なし |
| [𡧈 `U+2F86C`](glyph-records/17.md#u2f86c) | 未収録 | <img src="glyph-records/forms/2f86c.svg" alt="馬酔木明朝 2.007 の𡧈" width="42" height="42"> | 変更なし |
| [𢡊 `U+FACF`](glyph-records/17.md#ufacf) | 未収録 | <img src="glyph-records/forms/facf.svg" alt="馬酔木明朝 2.007 の𢡊" width="42" height="42"> | 変更なし |
| [𢡊 `U+2284A`](glyph-records/17.md#u2284a) | <img src="glyph-records/forms/2284a-seiji.svg" alt="一点明朝正字の𢡊" width="42" height="42"> | <img src="glyph-records/forms/2284a.svg" alt="馬酔木明朝 2.007 の𢡊" width="42" height="42"> | 変更なし |
| [𣏃 `U+233C3`](glyph-records/17.md#u233c3) | <img src="glyph-records/forms/233c3-seiji.svg" alt="一点明朝正字の𣏃" width="42" height="42"> | <img src="glyph-records/forms/233c3.svg" alt="馬酔木明朝 2.007 の𣏃" width="42" height="42"> | 変更なし |
| [𣏃 `U+2F8DD`](glyph-records/17.md#u2f8dd) | 未収録 | <img src="glyph-records/forms/2f8dd.svg" alt="馬酔木明朝 2.007 の𣏃" width="42" height="42"> | 変更なし |
| [𤘈 `U+24608`](glyph-records/17.md#u24608) | <img src="glyph-records/forms/24608-seiji.svg" alt="一点明朝正字の𤘈" width="42" height="42"> | <img src="glyph-records/forms/24608.svg" alt="馬酔木明朝 2.007 の𤘈" width="42" height="42"> | 変更なし |
| [𤘈 `U+2F923`](glyph-records/17.md#u2f923) | 未収録 | <img src="glyph-records/forms/2f923.svg" alt="馬酔木明朝 2.007 の𤘈" width="42" height="42"> | 変更なし |
| [𤠔 `U+24814`](glyph-records/17.md#u24814) | <img src="glyph-records/forms/24814-seiji.svg" alt="一点明朝正字の𤠔" width="42" height="42"> | <img src="glyph-records/forms/24814.svg" alt="馬酔木明朝 2.007 の𤠔" width="42" height="42"> | 変更なし |
| [𤠔 `U+2F927`](glyph-records/17.md#u2f927) | 未収録 | <img src="glyph-records/forms/2f927.svg" alt="馬酔木明朝 2.007 の𤠔" width="42" height="42"> | 変更なし |
| [𥾆 `U+25F86`](glyph-records/17.md#u25f86) | <img src="glyph-records/forms/25f86-seiji.svg" alt="一点明朝正字の𥾆" width="42" height="42"> | <img src="glyph-records/forms/25f86.svg" alt="馬酔木明朝 2.007 の𥾆" width="42" height="42"> | 変更なし |
| [𥾆 `U+2F96B`](glyph-records/17.md#u2f96b) | 未収録 | <img src="glyph-records/forms/2f96b.svg" alt="馬酔木明朝 2.007 の𥾆" width="42" height="42"> | 変更なし |

[続けて読む　18](glyph-records/18.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [𤉣 `U+24263`](glyph-records/18.md#u24263) | <img src="glyph-records/forms/24263-seiji.svg" alt="一点明朝正字の𤉣" width="42" height="42"> | <img src="glyph-records/forms/24263.svg" alt="馬酔木明朝 2.007 の𤉣" width="42" height="42"> | 変更なし |
| [𤉣 `U+2F91D`](glyph-records/18.md#u2f91d) | 未収録 | <img src="glyph-records/forms/2f91d.svg" alt="馬酔木明朝 2.007 の𤉣" width="42" height="42"> | 変更なし |
| [𤎫 `U+243AB`](glyph-records/18.md#u243ab) | <img src="glyph-records/forms/243ab-seiji.svg" alt="一点明朝正字の𤎫" width="42" height="42"> | <img src="glyph-records/forms/243ab.svg" alt="馬酔木明朝 2.007 の𤎫" width="42" height="42"> | 変更なし |
| [𤎫 `U+2F91F`](glyph-records/18.md#u2f91f) | 未収録 | <img src="glyph-records/forms/2f91f.svg" alt="馬酔木明朝 2.007 の𤎫" width="42" height="42"> | 変更なし |
| [𥃲 `U+250F2`](glyph-records/18.md#u250f2) | <img src="glyph-records/forms/250f2-seiji.svg" alt="一点明朝正字の𥃲" width="42" height="42"> | <img src="glyph-records/forms/250f2.svg" alt="馬酔木明朝 2.007 の𥃲" width="42" height="42"> | 変更なし |
| [𥃲 `U+2F942`](glyph-records/18.md#u2f942) | 未収録 | <img src="glyph-records/forms/2f942.svg" alt="馬酔木明朝 2.007 の𥃲" width="42" height="42"> | 変更なし |
| [𥉉 `U+FAD5`](glyph-records/18.md#ufad5) | 未収録 | <img src="glyph-records/forms/fad5.svg" alt="馬酔木明朝 2.007 の𥉉" width="42" height="42"> | 変更なし |
| [𥉉 `U+25249`](glyph-records/18.md#u25249) | <img src="glyph-records/forms/25249-seiji.svg" alt="一点明朝正字の𥉉" width="42" height="42"> | <img src="glyph-records/forms/25249.svg" alt="馬酔木明朝 2.007 の𥉉" width="42" height="42"> | 変更なし |
| [𦞧 `U+267A7`](glyph-records/18.md#u267a7) | <img src="glyph-records/forms/267a7-seiji.svg" alt="一点明朝正字の𦞧" width="42" height="42"> | <img src="glyph-records/forms/267a7.svg" alt="馬酔木明朝 2.007 の𦞧" width="42" height="42"> | 変更なし |
| [𦞧 `U+2F987`](glyph-records/18.md#u2f987) | 未収録 | <img src="glyph-records/forms/2f987.svg" alt="馬酔木明朝 2.007 の𦞧" width="42" height="42"> | 変更なし |
| [𦼬 `U+26F2C`](glyph-records/18.md#u26f2c) | <img src="glyph-records/forms/26f2c-seiji.svg" alt="一点明朝正字の𦼬" width="42" height="42"> | <img src="glyph-records/forms/26f2c.svg" alt="馬酔木明朝 2.007 の𦼬" width="42" height="42"> | 変更なし |
| [𦼬 `U+2F9AD`](glyph-records/18.md#u2f9ad) | 未収録 | <img src="glyph-records/forms/2f9ad.svg" alt="馬酔木明朝 2.007 の𦼬" width="42" height="42"> | 変更なし |
| [𧢮 `U+278AE`](glyph-records/18.md#u278ae) | <img src="glyph-records/forms/278ae-seiji.svg" alt="一点明朝正字の𧢮" width="42" height="42"> | <img src="glyph-records/forms/278ae.svg" alt="馬酔木明朝 2.007 の𧢮" width="42" height="42"> | 変更なし |
| [𧢮 `U+2F9CB`](glyph-records/18.md#u2f9cb) | 未収録 | <img src="glyph-records/forms/2f9cb.svg" alt="馬酔木明朝 2.007 の𧢮" width="42" height="42"> | 変更なし |
| [𨗭 `U+285ED`](glyph-records/18.md#u285ed) | <img src="glyph-records/forms/285ed-seiji.svg" alt="一点明朝正字の𨗭" width="42" height="42"> | <img src="glyph-records/forms/285ed.svg" alt="馬酔木明朝 2.007 の𨗭" width="42" height="42"> | 変更なし |
| [𨗭 `U+2F9E1`](glyph-records/18.md#u2f9e1) | 未収録 | <img src="glyph-records/forms/2f9e1.svg" alt="馬酔木明朝 2.007 の𨗭" width="42" height="42"> | 変更なし |
| [𨯺 `U+28BFA`](glyph-records/18.md#u28bfa) | <img src="glyph-records/forms/28bfa-seiji.svg" alt="一点明朝正字の𨯺" width="42" height="42"> | <img src="glyph-records/forms/28bfa.svg" alt="馬酔木明朝 2.007 の𨯺" width="42" height="42"> | 変更なし |
| [𨯺 `U+2F9ED`](glyph-records/18.md#u2f9ed) | 未収録 | <img src="glyph-records/forms/2f9ed.svg" alt="馬酔木明朝 2.007 の𨯺" width="42" height="42"> | 変更なし |
| [𩐊 `U+2940A`](glyph-records/18.md#u2940a) | <img src="glyph-records/forms/2940a-seiji.svg" alt="一点明朝正字の𩐊" width="42" height="42"> | <img src="glyph-records/forms/2940a.svg" alt="馬酔木明朝 2.007 の𩐊" width="42" height="42"> | 変更なし |
| [𩐊 `U+2F9FB`](glyph-records/18.md#u2f9fb) | 未収録 | <img src="glyph-records/forms/2f9fb.svg" alt="馬酔木明朝 2.007 の𩐊" width="42" height="42"> | 変更なし |

[続けて読む　19](glyph-records/19.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [𥘦 `U+25626`](glyph-records/19.md#u25626) | <img src="glyph-records/forms/25626-seiji.svg" alt="一点明朝正字の𥘦" width="42" height="42"> | <img src="glyph-records/forms/25626.svg" alt="馬酔木明朝 2.007 の𥘦" width="42" height="42"> | 変更なし |
| [𥘦 `U+2F952`](glyph-records/19.md#u2f952) | 未収録 | <img src="glyph-records/forms/2f952.svg" alt="馬酔木明朝 2.007 の𥘦" width="42" height="42"> | 変更なし |

[続けて読む　20](glyph-records/20.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [㒹 `U+34B9`](glyph-records/20.md#u34b9) | <img src="glyph-records/forms/34b9-seiji.svg" alt="一点明朝正字の㒹" width="42" height="42"> | <img src="glyph-records/forms/34b9.svg" alt="馬酔木明朝 2.007 の㒹" width="42" height="42"> | 変更なし |
| [㒹 `U+2F813`](glyph-records/20.md#u2f813) | 未収録 | <img src="glyph-records/forms/2f813.svg" alt="馬酔木明朝 2.007 の㒹" width="42" height="42"> | 変更なし |
| [㩬 `U+3A6C`](glyph-records/20.md#u3a6c) | <img src="glyph-records/forms/3a6c-seiji.svg" alt="一点明朝正字の㩬" width="42" height="42"> | <img src="glyph-records/forms/3a6c.svg" alt="馬酔木明朝 2.007 の㩬" width="42" height="42"> | 変更なし |
| [㩬 `U+2F8C7`](glyph-records/20.md#u2f8c7) | 未収録 | <img src="glyph-records/forms/2f8c7.svg" alt="馬酔木明朝 2.007 の㩬" width="42" height="42"> | 変更なし |
| [䦕 `U+4995`](glyph-records/20.md#u4995) | <img src="glyph-records/forms/4995-seiji.svg" alt="一点明朝正字の䦕" width="42" height="42"> | <img src="glyph-records/forms/4995.svg" alt="馬酔木明朝 2.007 の䦕" width="42" height="42"> | 変更なし |
| [䦕 `U+2F9EF`](glyph-records/20.md#u2f9ef) | 未収録 | <img src="glyph-records/forms/2f9ef.svg" alt="馬酔木明朝 2.007 の䦕" width="42" height="42"> | 変更なし |
| [劳 `U+52B3`](glyph-records/20.md#u52b3) | <img src="glyph-records/forms/52b3-seiji.svg" alt="一点明朝正字の劳" width="42" height="42"> | <img src="glyph-records/forms/52b3.svg" alt="馬酔木明朝 2.007 の劳" width="42" height="42"> | 変更なし |
| [劳 `U+2F992`](glyph-records/20.md#u2f992) | 未収録 | <img src="glyph-records/forms/2f992.svg" alt="馬酔木明朝 2.007 の劳" width="42" height="42"> | 変更なし |
| [嵮 `U+5D6E`](glyph-records/20.md#u5d6e) | <img src="glyph-records/forms/5d6e-seiji.svg" alt="一点明朝正字の嵮" width="42" height="42"> | <img src="glyph-records/forms/5d6e.svg" alt="馬酔木明朝 2.007 の嵮" width="42" height="42"> | 変更なし |
| [嵮 `U+2F87E`](glyph-records/20.md#u2f87e) | 未収録 | <img src="glyph-records/forms/2f87e.svg" alt="馬酔木明朝 2.007 の嵮" width="42" height="42"> | 変更なし |
| [𡴋 `U+21D0B`](glyph-records/20.md#u21d0b) | <img src="glyph-records/forms/21d0b-seiji.svg" alt="一点明朝正字の𡴋" width="42" height="42"> | <img src="glyph-records/forms/21d0b.svg" alt="馬酔木明朝 2.007 の𡴋" width="42" height="42"> | 変更なし |
| [𡴋 `U+2F8F8`](glyph-records/20.md#u2f8f8) | 未収録 | <img src="glyph-records/forms/2f8f8.svg" alt="馬酔木明朝 2.007 の𡴋" width="42" height="42"> | 変更なし |
| [𢡄 `U+FAD0`](glyph-records/20.md#ufad0) | 未収録 | <img src="glyph-records/forms/fad0.svg" alt="馬酔木明朝 2.007 の𢡄" width="42" height="42"> | 変更なし |
| [𢡄 `U+22844`](glyph-records/20.md#u22844) | <img src="glyph-records/forms/22844-seiji.svg" alt="一点明朝正字の𢡄" width="42" height="42"> | <img src="glyph-records/forms/22844.svg" alt="馬酔木明朝 2.007 の𢡄" width="42" height="42"> | 変更なし |
| [𣲼 `U+23CBC`](glyph-records/20.md#u23cbc) | <img src="glyph-records/forms/23cbc-seiji.svg" alt="一点明朝正字の𣲼" width="42" height="42"> | <img src="glyph-records/forms/23cbc.svg" alt="馬酔木明朝 2.007 の𣲼" width="42" height="42"> | 変更なし |
| [𣲼 `U+2F8FB`](glyph-records/20.md#u2f8fb) | 未収録 | <img src="glyph-records/forms/2f8fb.svg" alt="馬酔木明朝 2.007 の𣲼" width="42" height="42"> | 変更なし |
| [𣽞 `U+23F5E`](glyph-records/20.md#u23f5e) | <img src="glyph-records/forms/23f5e-seiji.svg" alt="一点明朝正字の𣽞" width="42" height="42"> | <img src="glyph-records/forms/23f5e.svg" alt="馬酔木明朝 2.007 の𣽞" width="42" height="42"> | 変更なし |
| [𣽞 `U+2F910`](glyph-records/20.md#u2f910) | 未収録 | <img src="glyph-records/forms/2f910.svg" alt="馬酔木明朝 2.007 の𣽞" width="42" height="42"> | 変更なし |
| [𥄙 `U+25119`](glyph-records/20.md#u25119) | <img src="glyph-records/forms/25119-seiji.svg" alt="一点明朝正字の𥄙" width="42" height="42"> | <img src="glyph-records/forms/25119.svg" alt="馬酔木明朝 2.007 の𥄙" width="42" height="42"> | 変更なし |
| [𥄙 `U+2F943`](glyph-records/20.md#u2f943) | 未収録 | <img src="glyph-records/forms/2f943.svg" alt="馬酔木明朝 2.007 の𥄙" width="42" height="42"> | 変更なし |

[続けて読む　21](glyph-records/21.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [䕫 `U+456B`](glyph-records/21.md#u456b) | <img src="glyph-records/forms/456b-seiji.svg" alt="一点明朝正字の䕫" width="42" height="42"> | <img src="glyph-records/forms/456b.svg" alt="馬酔木明朝 2.007 の䕫" width="42" height="42"> | 変更なし |
| [䕫 `U+2F9B2`](glyph-records/21.md#u2f9b2) | 未収録 | <img src="glyph-records/forms/2f9b2.svg" alt="馬酔木明朝 2.007 の䕫" width="42" height="42"> | 変更なし |
| [丽 `U+4E3D`](glyph-records/21.md#u4e3d) | <img src="glyph-records/forms/4e3d-seiji.svg" alt="一点明朝正字の丽" width="42" height="42"> | <img src="glyph-records/forms/4e3d.svg" alt="馬酔木明朝 2.007 の丽" width="42" height="42"> | 変更なし |
| [丽 `U+2F800`](glyph-records/21.md#u2f800) | 未収録 | <img src="glyph-records/forms/2f800.svg" alt="馬酔木明朝 2.007 の丽" width="42" height="42"> | 変更なし |
| [𠭣 `U+20B63`](glyph-records/21.md#u20b63) | <img src="glyph-records/forms/20b63-seiji.svg" alt="一点明朝正字の𠭣" width="42" height="42"> | <img src="glyph-records/forms/20b63.svg" alt="馬酔木明朝 2.007 の𠭣" width="42" height="42"> | 変更なし |
| [𠭣 `U+2F838`](glyph-records/21.md#u2f838) | 未収録 | <img src="glyph-records/forms/2f838.svg" alt="馬酔木明朝 2.007 の𠭣" width="42" height="42"> | 変更なし |
| [𢌱 `U+22331`](glyph-records/21.md#u22331) | <img src="glyph-records/forms/22331-seiji.svg" alt="一点明朝正字の𢌱" width="42" height="42"> | <img src="glyph-records/forms/22331.svg" alt="馬酔木明朝 2.007 の𢌱" width="42" height="42"> | 変更なし |
| [𢌱 `U+2F891`](glyph-records/21.md#u2f891) | 未収録 | <img src="glyph-records/forms/2f891.svg" alt="馬酔木明朝 2.007 の𢌱" width="42" height="42"> | 変更なし |
| [𢌱 `U+2F892`](glyph-records/21.md#u2f892) | 未収録 | <img src="glyph-records/forms/2f892.svg" alt="馬酔木明朝 2.007 の𢌱" width="42" height="42"> | 変更なし |
| [𣑭 `U+2346D`](glyph-records/21.md#u2346d) | <img src="glyph-records/forms/2346d-seiji.svg" alt="一点明朝正字の𣑭" width="42" height="42"> | <img src="glyph-records/forms/2346d.svg" alt="馬酔木明朝 2.007 の𣑭" width="42" height="42"> | 変更なし |
| [𣑭 `U+2F8E3`](glyph-records/21.md#u2f8e3) | 未収録 | <img src="glyph-records/forms/2f8e3.svg" alt="馬酔木明朝 2.007 の𣑭" width="42" height="42"> | 変更なし |
| [𣫺 `U+23AFA`](glyph-records/21.md#u23afa) | <img src="glyph-records/forms/23afa-seiji.svg" alt="一点明朝正字の𣫺" width="42" height="42"> | <img src="glyph-records/forms/23afa.svg" alt="馬酔木明朝 2.007 の𣫺" width="42" height="42"> | 変更なし |
| [𣫺 `U+2F8F9`](glyph-records/21.md#u2f8f9) | 未収録 | <img src="glyph-records/forms/2f8f9.svg" alt="馬酔木明朝 2.007 の𣫺" width="42" height="42"> | 変更なし |
| [𦉇 `U+26247`](glyph-records/21.md#u26247) | <img src="glyph-records/forms/26247-seiji.svg" alt="一点明朝正字の𦉇" width="42" height="42"> | <img src="glyph-records/forms/26247.svg" alt="馬酔木明朝 2.007 の𦉇" width="42" height="42"> | 変更なし |
| [𦉇 `U+2F973`](glyph-records/21.md#u2f973) | 未収録 | <img src="glyph-records/forms/2f973.svg" alt="馬酔木明朝 2.007 の𦉇" width="42" height="42"> | 変更なし |
| [湼 `U+6E7C`](glyph-records/21.md#u6e7c) | <img src="glyph-records/forms/6e7c-seiji.svg" alt="一点明朝正字の湼" width="42" height="42"> | <img src="glyph-records/forms/6e7c.svg" alt="馬酔木明朝 2.007 の湼" width="42" height="42"> | 変更なし |
| [𨶑 `U+28D91`](glyph-records/21.md#u28d91) | <img src="glyph-records/forms/28d91-seiji.svg" alt="一点明朝正字の𨶑" width="42" height="42"> | <img src="glyph-records/forms/28d91.svg" alt="馬酔木明朝 2.007 の𨶑" width="42" height="42"> | 変更なし |
| [𩚚 `U+2969A`](glyph-records/21.md#u2969a) | <img src="glyph-records/forms/2969a-seiji.svg" alt="一点明朝正字の𩚚" width="42" height="42"> | <img src="glyph-records/forms/2969a.svg" alt="馬酔木明朝 2.007 の𩚚" width="42" height="42"> | 変更なし |

[続けて読む　22](glyph-records/22.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [㺬 `U+3EAC`](glyph-records/22.md#u3eac) | <img src="glyph-records/forms/3eac-seiji.svg" alt="一点明朝正字の㺬" width="42" height="42"> | <img src="glyph-records/forms/3eac.svg" alt="馬酔木明朝 2.007 の㺬" width="42" height="42"> | 変更なし |
| [㺬 `U+2F92A`](glyph-records/22.md#u2f92a) | 未収録 | <img src="glyph-records/forms/2f92a.svg" alt="馬酔木明朝 2.007 の㺬" width="42" height="42"> | 変更なし |
| [䊠 `U+42A0`](glyph-records/22.md#u42a0) | <img src="glyph-records/forms/42a0-seiji.svg" alt="一点明朝正字の䊠" width="42" height="42"> | <img src="glyph-records/forms/42a0.svg" alt="馬酔木明朝 2.007 の䊠" width="42" height="42"> | 変更なし |
| [䊠 `U+2F967`](glyph-records/22.md#u2f967) | 未収録 | <img src="glyph-records/forms/2f967.svg" alt="馬酔木明朝 2.007 の䊠" width="42" height="42"> | 変更なし |
| [𡷦 `U+21DE6`](glyph-records/22.md#u21de6) | <img src="glyph-records/forms/21de6-seiji.svg" alt="一点明朝正字の𡷦" width="42" height="42"> | <img src="glyph-records/forms/21de6.svg" alt="馬酔木明朝 2.007 の𡷦" width="42" height="42"> | 変更なし |
| [𡷦 `U+2F87D`](glyph-records/22.md#u2f87d) | 未収録 | <img src="glyph-records/forms/2f87d.svg" alt="馬酔木明朝 2.007 の𡷦" width="42" height="42"> | 変更なし |
| [𦳕 `U+26CD5`](glyph-records/22.md#u26cd5) | <img src="glyph-records/forms/26cd5-seiji.svg" alt="一点明朝正字の𦳕" width="42" height="42"> | <img src="glyph-records/forms/26cd5.svg" alt="馬酔木明朝 2.007 の𦳕" width="42" height="42"> | 変更なし |
| [𦳕 `U+2F9A6`](glyph-records/22.md#u2f9a6) | 未収録 | <img src="glyph-records/forms/2f9a6.svg" alt="馬酔木明朝 2.007 の𦳕" width="42" height="42"> | 変更なし |
| [𨵷 `U+28D77`](glyph-records/22.md#u28d77) | <img src="glyph-records/forms/28d77-seiji.svg" alt="一点明朝正字の𨵷" width="42" height="42"> | <img src="glyph-records/forms/28d77.svg" alt="馬酔木明朝 2.007 の𨵷" width="42" height="42"> | 変更なし |
| [𨵷 `U+2F9F1`](glyph-records/22.md#u2f9f1) | 未収録 | <img src="glyph-records/forms/2f9f1.svg" alt="馬酔木明朝 2.007 の𨵷" width="42" height="42"> | 変更なし |
| [𥥼 `U+2597C`](glyph-records/22.md#u2597c) | <img src="glyph-records/forms/2597c-seiji.svg" alt="一点明朝正字の𥥼" width="42" height="42"> | <img src="glyph-records/forms/2597c.svg" alt="馬酔木明朝 2.007 の𥥼" width="42" height="42"> | 変更なし |
| [𥥼 `U+2F95C`](glyph-records/22.md#u2f95c) | 未収録 | <img src="glyph-records/forms/2f95c.svg" alt="馬酔木明朝 2.007 の𥥼" width="42" height="42"> | 変更なし |
| [𨗒 `U+285D2`](glyph-records/22.md#u285d2) | <img src="glyph-records/forms/285d2-seiji.svg" alt="一点明朝正字の𨗒" width="42" height="42"> | <img src="glyph-records/forms/285d2.svg" alt="馬酔木明朝 2.007 の𨗒" width="42" height="42"> | 変更なし |
| [𨗒 `U+2F9E0`](glyph-records/22.md#u2f9e0) | 未収録 | <img src="glyph-records/forms/2f9e0.svg" alt="馬酔木明朝 2.007 の𨗒" width="42" height="42"> | 変更なし |
| [𡘞 `U+2161E`](glyph-records/22.md#u2161e) | <img src="glyph-records/forms/2161e-seiji.svg" alt="一点明朝正字の𡘞" width="42" height="42"> | <img src="glyph-records/forms/2161e.svg" alt="馬酔木明朝 2.007 の𡘞" width="42" height="42"> | 変更なし |
| [𤔩 `U+24529`](glyph-records/22.md#u24529) | <img src="glyph-records/forms/24529-seiji.svg" alt="一点明朝正字の𤔩" width="42" height="42"> | <img src="glyph-records/forms/24529.svg" alt="馬酔木明朝 2.007 の𤔩" width="42" height="42"> | 変更なし |
| [𩚅 `U+29685`](glyph-records/22.md#u29685) | <img src="glyph-records/forms/29685-seiji.svg" alt="一点明朝正字の𩚅" width="42" height="42"> | <img src="glyph-records/forms/29685.svg" alt="馬酔木明朝 2.007 の𩚅" width="42" height="42"> | 変更なし |

[続けて読む　23](glyph-records/23.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [仌 `U+4ECC`](glyph-records/23.md#u4ecc) | <img src="glyph-records/forms/4ecc-seiji.svg" alt="一点明朝正字の仌" width="42" height="42"> | <img src="glyph-records/forms/4ecc.svg" alt="馬酔木明朝 2.007 の仌" width="42" height="42"> | 変更なし |
| [仌 `U+2F819`](glyph-records/23.md#u2f819) | 未収録 | <img src="glyph-records/forms/2f819.svg" alt="馬酔木明朝 2.007 の仌" width="42" height="42"> | 変更なし |
| [䯎 `U+4BCE`](glyph-records/23.md#u4bce) | <img src="glyph-records/forms/4bce-seiji.svg" alt="一点明朝正字の䯎" width="42" height="42"> | <img src="glyph-records/forms/4bce.svg" alt="馬酔木明朝 2.007 の䯎" width="42" height="42"> | 変更なし |
| [䯎 `U+2FA08`](glyph-records/23.md#u2fa08) | 未収録 | <img src="glyph-records/forms/2fa08.svg" alt="馬酔木明朝 2.007 の䯎" width="42" height="42"> | 変更なし |
| [𡷤 `U+21DE4`](glyph-records/23.md#u21de4) | <img src="glyph-records/forms/21de4-seiji.svg" alt="一点明朝正字の𡷤" width="42" height="42"> | <img src="glyph-records/forms/21de4.svg" alt="馬酔木明朝 2.007 の𡷤" width="42" height="42"> | 変更なし |
| [𡷤 `U+2F87B`](glyph-records/23.md#u2f87b) | 未収録 | <img src="glyph-records/forms/2f87b.svg" alt="馬酔木明朝 2.007 の𡷤" width="42" height="42"> | 変更なし |
| [𦇚 `U+261DA`](glyph-records/23.md#u261da) | <img src="glyph-records/forms/261da-seiji.svg" alt="一点明朝正字の𦇚" width="42" height="42"> | <img src="glyph-records/forms/261da.svg" alt="馬酔木明朝 2.007 の𦇚" width="42" height="42"> | 変更なし |
| [𦇚 `U+2F898`](glyph-records/23.md#u2f898) | 未収録 | <img src="glyph-records/forms/2f898.svg" alt="馬酔木明朝 2.007 の𦇚" width="42" height="42"> | 変更なし |
| [𤰶 `U+24C36`](glyph-records/23.md#u24c36) | <img src="glyph-records/forms/24c36-seiji.svg" alt="一点明朝正字の𤰶" width="42" height="42"> | <img src="glyph-records/forms/24c36.svg" alt="馬酔木明朝 2.007 の𤰶" width="42" height="42"> | 変更なし |
| [𤰶 `U+2F935`](glyph-records/23.md#u2f935) | 未収録 | <img src="glyph-records/forms/2f935.svg" alt="馬酔木明朝 2.007 の𤰶" width="42" height="42"> | 変更なし |
| [㤜 `U+391C`](glyph-records/23.md#u391c) | <img src="glyph-records/forms/391c-seiji.svg" alt="一点明朝正字の㤜" width="42" height="42"> | <img src="glyph-records/forms/391c.svg" alt="馬酔木明朝 2.007 の㤜" width="42" height="42"> | 変更なし |
| [㤜 `U+2F8A2`](glyph-records/23.md#u2f8a2) | 未収録 | <img src="glyph-records/forms/2f8a2.svg" alt="馬酔木明朝 2.007 の㤜" width="42" height="42"> | 変更なし |
| [鷼 `U+9DFC`](glyph-records/23.md#u9dfc) | <img src="glyph-records/forms/9dfc-seiji.svg" alt="一点明朝正字の鷼" width="42" height="42"> | <img src="glyph-records/forms/9dfc.svg" alt="馬酔木明朝 2.007 の鷼" width="42" height="42"> | 変更なし |
| [墎 `U+588E`](glyph-records/23.md#u588e) | <img src="glyph-records/forms/588e-seiji.svg" alt="一点明朝正字の墎" width="42" height="42"> | <img src="glyph-records/forms/588e.svg" alt="馬酔木明朝 2.007 の墎" width="42" height="42"> | 変更なし |
| [驆 `U+9A46`](glyph-records/23.md#u9a46) | <img src="glyph-records/forms/9a46-seiji.svg" alt="一点明朝正字の驆" width="42" height="42"> | <img src="glyph-records/forms/9a46.svg" alt="馬酔木明朝 2.007 の驆" width="42" height="42"> | 変更なし |
| [𤶛 `U+24D9B`](glyph-records/23.md#u24d9b) | <img src="glyph-records/forms/24d9b-seiji.svg" alt="一点明朝正字の𤶛" width="42" height="42"> | <img src="glyph-records/forms/24d9b.svg" alt="馬酔木明朝 2.007 の𤶛" width="42" height="42"> | 変更なし |

[続けて読む　24](glyph-records/24.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [㒻 `U+34BB`](glyph-records/24.md#u34bb) | <img src="glyph-records/forms/34bb-seiji.svg" alt="一点明朝正字の㒻" width="42" height="42"> | <img src="glyph-records/forms/34bb.svg" alt="馬酔木明朝 2.007 の㒻" width="42" height="42"> | 変更なし |
| [㒻 `U+2F9CA`](glyph-records/24.md#u2f9ca) | 未収録 | <img src="glyph-records/forms/2f9ca.svg" alt="馬酔木明朝 2.007 の㒻" width="42" height="42"> | 変更なし |
| [䪲 `U+4AB2`](glyph-records/24.md#u4ab2) | <img src="glyph-records/forms/4ab2-seiji.svg" alt="一点明朝正字の䪲" width="42" height="42"> | <img src="glyph-records/forms/4ab2.svg" alt="馬酔木明朝 2.007 の䪲" width="42" height="42"> | 変更なし |
| [䪲 `U+2F9FC`](glyph-records/24.md#u2f9fc) | 未収録 | <img src="glyph-records/forms/2f9fc.svg" alt="馬酔木明朝 2.007 の䪲" width="42" height="42"> | 変更なし |
| [𠠄 `U+20804`](glyph-records/24.md#u20804) | <img src="glyph-records/forms/20804-seiji.svg" alt="一点明朝正字の𠠄" width="42" height="42"> | <img src="glyph-records/forms/20804.svg" alt="馬酔木明朝 2.007 の𠠄" width="42" height="42"> | 変更なし |
| [𠠄 `U+2F9D9`](glyph-records/24.md#u2f9d9) | 未収録 | <img src="glyph-records/forms/2f9d9.svg" alt="馬酔木明朝 2.007 の𠠄" width="42" height="42"> | 変更なし |
| [𥐝 `U+2541D`](glyph-records/24.md#u2541d) | <img src="glyph-records/forms/2541d-seiji.svg" alt="一点明朝正字の𥐝" width="42" height="42"> | <img src="glyph-records/forms/2541d.svg" alt="馬酔木明朝 2.007 の𥐝" width="42" height="42"> | 変更なし |
| [𥐝 `U+2F94D`](glyph-records/24.md#u2f94d) | 未収録 | <img src="glyph-records/forms/2f94d.svg" alt="馬酔木明朝 2.007 の𥐝" width="42" height="42"> | 変更なし |
| [𦈨 `U+26228`](glyph-records/24.md#u26228) | <img src="glyph-records/forms/26228-seiji.svg" alt="一点明朝正字の𦈨" width="42" height="42"> | <img src="glyph-records/forms/26228.svg" alt="馬酔木明朝 2.007 の𦈨" width="42" height="42"> | 変更なし |
| [𦈨 `U+2F972`](glyph-records/24.md#u2f972) | 未収録 | <img src="glyph-records/forms/2f972.svg" alt="馬酔木明朝 2.007 の𦈨" width="42" height="42"> | 変更なし |
| [𦌾 `U+2633E`](glyph-records/24.md#u2633e) | <img src="glyph-records/forms/2633e-seiji.svg" alt="一点明朝正字の𦌾" width="42" height="42"> | <img src="glyph-records/forms/2633e.svg" alt="馬酔木明朝 2.007 の𦌾" width="42" height="42"> | <img src="glyph-records/forms/2633e-next.svg" alt="𦌾の2.008の字形" width="42" height="42"> |
| [𦌾 `U+2F977`](glyph-records/24.md#u2f977) | 未収録 | <img src="glyph-records/forms/2f977.svg" alt="馬酔木明朝 2.007 の𦌾" width="42" height="42"> | <img src="glyph-records/forms/2633e-next.svg" alt="𦌾の2.008の字形" width="42" height="42"> |
| [𦾱 `U+26FB1`](glyph-records/24.md#u26fb1) | <img src="glyph-records/forms/26fb1-seiji.svg" alt="一点明朝正字の𦾱" width="42" height="42"> | <img src="glyph-records/forms/26fb1.svg" alt="馬酔木明朝 2.007 の𦾱" width="42" height="42"> | 変更なし |
| [𦾱 `U+2F9B0`](glyph-records/24.md#u2f9b0) | 未収録 | <img src="glyph-records/forms/2f9b0.svg" alt="馬酔木明朝 2.007 の𦾱" width="42" height="42"> | 変更なし |
| [𢆃 `U+22183`](glyph-records/24.md#u22183) | <img src="glyph-records/forms/22183-seiji.svg" alt="一点明朝正字の𢆃" width="42" height="42"> | <img src="glyph-records/forms/22183.svg" alt="馬酔木明朝 2.007 の𢆃" width="42" height="42"> | 変更なし |
| [𢆃 `U+2F889`](glyph-records/24.md#u2f889) | 未収録 | <img src="glyph-records/forms/2f889.svg" alt="馬酔木明朝 2.007 の𢆃" width="42" height="42"> | 変更なし |
| [䙜 `U+465C`](glyph-records/24.md#u465c) | <img src="glyph-records/forms/465c-seiji.svg" alt="一点明朝正字の䙜" width="42" height="42"> | <img src="glyph-records/forms/465c.svg" alt="馬酔木明朝 2.007 の䙜" width="42" height="42"> | 変更なし |
| [𥥔 `U+25954`](glyph-records/24.md#u25954) | <img src="glyph-records/forms/25954-seiji.svg" alt="一点明朝正字の𥥔" width="42" height="42"> | <img src="glyph-records/forms/25954.svg" alt="馬酔木明朝 2.007 の𥥔" width="42" height="42"> | 変更なし |

[続けて読む　25](glyph-records/25.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [㮝 `U+3B9D`](glyph-records/25.md#u3b9d) | <img src="glyph-records/forms/3b9d-seiji.svg" alt="一点明朝正字の㮝" width="42" height="42"> | <img src="glyph-records/forms/3b9d.svg" alt="馬酔木明朝 2.007 の㮝" width="42" height="42"> | 変更なし |
| [㮝 `U+FAD2`](glyph-records/25.md#ufad2) | 未収録 | <img src="glyph-records/forms/fad2.svg" alt="馬酔木明朝 2.007 の㮝" width="42" height="42"> | 変更なし |
| [㮝 `U+2F8E7`](glyph-records/25.md#u2f8e7) | 未収録 | <img src="glyph-records/forms/2f8e7.svg" alt="馬酔木明朝 2.007 の㮝" width="42" height="42"> | 変更なし |
| [㺸 `U+3EB8`](glyph-records/25.md#u3eb8) | <img src="glyph-records/forms/3eb8-seiji.svg" alt="一点明朝正字の㺸" width="42" height="42"> | <img src="glyph-records/forms/3eb8.svg" alt="馬酔木明朝 2.007 の㺸" width="42" height="42"> | 変更なし |
| [㺸 `U+2F92C`](glyph-records/25.md#u2f92c) | 未収録 | <img src="glyph-records/forms/2f92c.svg" alt="馬酔木明朝 2.007 の㺸" width="42" height="42"> | 変更なし |
| [㺸 `U+2F92D`](glyph-records/25.md#u2f92d) | 未収録 | <img src="glyph-records/forms/2f92d.svg" alt="馬酔木明朝 2.007 の㺸" width="42" height="42"> | 変更なし |
| [蟡 `U+87E1`](glyph-records/25.md#u87e1) | <img src="glyph-records/forms/87e1-seiji.svg" alt="一点明朝正字の蟡" width="42" height="42"> | <img src="glyph-records/forms/87e1.svg" alt="馬酔木明朝 2.007 の蟡" width="42" height="42"> | 変更なし |
| [蟡 `U+2F9C0`](glyph-records/25.md#u2f9c0) | 未収録 | <img src="glyph-records/forms/2f9c0.svg" alt="馬酔木明朝 2.007 の蟡" width="42" height="42"> | 変更なし |
| [邔 `U+9094`](glyph-records/25.md#u9094) | <img src="glyph-records/forms/9094-seiji.svg" alt="一点明朝正字の邔" width="42" height="42"> | <img src="glyph-records/forms/9094.svg" alt="馬酔木明朝 2.007 の邔" width="42" height="42"> | 変更なし |
| [邔 `U+2F9E2`](glyph-records/25.md#u2f9e2) | 未収録 | <img src="glyph-records/forms/2f9e2.svg" alt="馬酔木明朝 2.007 の邔" width="42" height="42"> | 変更なし |
| [𥪧 `U+25AA7`](glyph-records/25.md#u25aa7) | <img src="glyph-records/forms/25aa7-seiji.svg" alt="一点明朝正字の𥪧" width="42" height="42"> | <img src="glyph-records/forms/25aa7.svg" alt="馬酔木明朝 2.007 の𥪧" width="42" height="42"> | 変更なし |
| [𥪧 `U+2F95D`](glyph-records/25.md#u2f95d) | 未収録 | <img src="glyph-records/forms/2f95d.svg" alt="馬酔木明朝 2.007 の𥪧" width="42" height="42"> | 変更なし |
| [𥪧 `U+2F95E`](glyph-records/25.md#u2f95e) | 未収録 | <img src="glyph-records/forms/2f95e.svg" alt="馬酔木明朝 2.007 の𥪧" width="42" height="42"> | 変更なし |
| [䳸 `U+4CF8`](glyph-records/25.md#u4cf8) | <img src="glyph-records/forms/4cf8-seiji.svg" alt="一点明朝正字の䳸" width="42" height="42"> | <img src="glyph-records/forms/4cf8.svg" alt="馬酔木明朝 2.007 の䳸" width="42" height="42"> | 変更なし |
| [䳸 `U+2FA11`](glyph-records/25.md#u2fa11) | 未収録 | <img src="glyph-records/forms/2fa11.svg" alt="馬酔木明朝 2.007 の䳸" width="42" height="42"> | 変更なし |
| [䏙 `U+43D9`](glyph-records/25.md#u43d9) | <img src="glyph-records/forms/43d9-seiji.svg" alt="一点明朝正字の䏙" width="42" height="42"> | <img src="glyph-records/forms/43d9.svg" alt="馬酔木明朝 2.007 の䏙" width="42" height="42"> | 変更なし |
| [䏙 `U+2F8D7`](glyph-records/25.md#u2f8d7) | 未収録 | <img src="glyph-records/forms/2f8d7.svg" alt="馬酔木明朝 2.007 の䏙" width="42" height="42"> | 変更なし |
| [𣎓 `U+23393`](glyph-records/25.md#u23393) | <img src="glyph-records/forms/23393-seiji.svg" alt="一点明朝正字の𣎓" width="42" height="42"> | <img src="glyph-records/forms/23393.svg" alt="馬酔木明朝 2.007 の𣎓" width="42" height="42"> | 変更なし |
| [𣎓 `U+2F989`](glyph-records/25.md#u2f989) | 未収録 | <img src="glyph-records/forms/2f989.svg" alt="馬酔木明朝 2.007 の𣎓" width="42" height="42"> | 変更なし |
| [𠘺 `U+2063A`](glyph-records/25.md#u2063a) | <img src="glyph-records/forms/2063a-seiji.svg" alt="一点明朝正字の𠘺" width="42" height="42"> | <img src="glyph-records/forms/2063a.svg" alt="馬酔木明朝 2.007 の𠘺" width="42" height="42"> | 変更なし |
| [𠘺 `U+2F80D`](glyph-records/25.md#u2f80d) | 未収録 | <img src="glyph-records/forms/2f80d.svg" alt="馬酔木明朝 2.007 の𠘺" width="42" height="42"> | 変更なし |
| [蝫 `U+876B`](glyph-records/25.md#u876b) | <img src="glyph-records/forms/876b-seiji.svg" alt="一点明朝正字の蝫" width="42" height="42"> | <img src="glyph-records/forms/876b.svg" alt="馬酔木明朝 2.007 の蝫" width="42" height="42"> | <img src="glyph-records/forms/876b-next.svg" alt="蝫の2.008の字形" width="42" height="42"> |
| [蝫 `U+2F9BD`](glyph-records/25.md#u2f9bd) | 未収録 | <img src="glyph-records/forms/2f9bd.svg" alt="馬酔木明朝 2.007 の蝫" width="42" height="42"> | <img src="glyph-records/forms/876b-next.svg" alt="蝫の2.008の字形" width="42" height="42"> |

[続けて読む　26](glyph-records/26.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [㶑 `U+3D91`](glyph-records/26.md#u3d91) | 未収録 | <img src="glyph-records/forms/3d91.svg" alt="馬酔木明朝 2.007 の㶑" width="42" height="42"> | 変更なし |
| [堓 `U+5813`](glyph-records/26.md#u5813) | 未収録 | <img src="glyph-records/forms/5813.svg" alt="馬酔木明朝 2.007 の堓" width="42" height="42"> | 変更なし |
| [𠘐 `U+20610`](glyph-records/26.md#u20610) | 未収録 | <img src="glyph-records/forms/20610.svg" alt="馬酔木明朝 2.007 の𠘐" width="42" height="42"> | 変更なし |
| [𠼫 `U+20F2B`](glyph-records/26.md#u20f2b) | 未収録 | <img src="glyph-records/forms/20f2b.svg" alt="馬酔木明朝 2.007 の𠼫" width="42" height="42"> | 変更なし |
| [𨵙 `U+28D59`](glyph-records/26.md#u28d59) | 未収録 | <img src="glyph-records/forms/28d59.svg" alt="馬酔木明朝 2.007 の𨵙" width="42" height="42"> | 変更なし |
| [篐 `U+7BD0`](glyph-records/26.md#u7bd0) | 未収録 | <img src="glyph-records/forms/7bd0.svg" alt="馬酔木明朝 2.007 の篐" width="42" height="42"> | 変更なし |
| [𡰷 `U+21C37`](glyph-records/26.md#u21c37) | 未収録 | <img src="glyph-records/forms/21c37.svg" alt="馬酔木明朝 2.007 の𡰷" width="42" height="42"> | 変更なし |
| [𧞃 `U+27783`](glyph-records/26.md#u27783) | 未収録 | <img src="glyph-records/forms/27783.svg" alt="馬酔木明朝 2.007 の𧞃" width="42" height="42"> | 変更なし |
| [𤍠 `U+24360`](glyph-records/26.md#u24360) | 未収録 | <img src="glyph-records/forms/24360.svg" alt="馬酔木明朝 2.007 の𤍠" width="42" height="42"> | 変更なし |
| [𪮮 `U+2ABAE`](glyph-records/26.md#u2abae) | 未収録 | <img src="glyph-records/forms/2abae.svg" alt="馬酔木明朝 2.007 の𪮮" width="42" height="42"> | 変更なし |

[続けて読む　27](glyph-records/27.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [㬙 `U+3B19`](glyph-records/27.md#u3b19) | <img src="glyph-records/forms/3b19-seiji.svg" alt="一点明朝正字の㬙" width="42" height="42"> | <img src="glyph-records/forms/3b19.svg" alt="馬酔木明朝 2.007 の㬙" width="42" height="42"> | <img src="glyph-records/forms/3b19-next.svg" alt="㬙の2.008の字形" width="42" height="42"> |
| [㬙 `U+2F8CE`](glyph-records/27.md#u2f8ce) | 未収録 | <img src="glyph-records/forms/2f8ce.svg" alt="馬酔木明朝 2.007 の㬙" width="42" height="42"> | <img src="glyph-records/forms/3b19-next.svg" alt="㬙の2.008の字形" width="42" height="42"> |
| [䄯 `U+412F`](glyph-records/27.md#u412f) | <img src="glyph-records/forms/412f-seiji.svg" alt="一点明朝正字の䄯" width="42" height="42"> | <img src="glyph-records/forms/412f.svg" alt="馬酔木明朝 2.007 の䄯" width="42" height="42"> | <img src="glyph-records/forms/412f-next.svg" alt="䄯の2.008の字形" width="42" height="42"> |
| [䄯 `U+2F958`](glyph-records/27.md#u2f958) | 未収録 | <img src="glyph-records/forms/2f958.svg" alt="馬酔木明朝 2.007 の䄯" width="42" height="42"> | <img src="glyph-records/forms/412f-next.svg" alt="䄯の2.008の字形" width="42" height="42"> |
| [䌁 `U+4301`](glyph-records/27.md#u4301) | <img src="glyph-records/forms/4301-seiji.svg" alt="一点明朝正字の䌁" width="42" height="42"> | <img src="glyph-records/forms/4301.svg" alt="馬酔木明朝 2.007 の䌁" width="42" height="42"> | 変更なし |
| [䌁 `U+2F96D`](glyph-records/27.md#u2f96d) | 未収録 | <img src="glyph-records/forms/2f96d.svg" alt="馬酔木明朝 2.007 の䌁" width="42" height="42"> | 変更なし |
| [䍙 `U+4359`](glyph-records/27.md#u4359) | <img src="glyph-records/forms/4359-seiji.svg" alt="一点明朝正字の䍙" width="42" height="42"> | <img src="glyph-records/forms/4359.svg" alt="馬酔木明朝 2.007 の䍙" width="42" height="42"> | <img src="glyph-records/forms/4359-next.svg" alt="䍙の2.008の字形" width="42" height="42"> |
| [䍙 `U+2F974`](glyph-records/27.md#u2f974) | 未収録 | <img src="glyph-records/forms/2f974.svg" alt="馬酔木明朝 2.007 の䍙" width="42" height="42"> | <img src="glyph-records/forms/4359-next.svg" alt="䍙の2.008の字形" width="42" height="42"> |
| [䏕 `U+43D5`](glyph-records/27.md#u43d5) | <img src="glyph-records/forms/43d5-seiji.svg" alt="一点明朝正字の䏕" width="42" height="42"> | <img src="glyph-records/forms/43d5.svg" alt="馬酔木明朝 2.007 の䏕" width="42" height="42"> | 変更なし |
| [䏕 `U+2F981`](glyph-records/27.md#u2f981) | 未収録 | <img src="glyph-records/forms/2f981.svg" alt="馬酔木明朝 2.007 の䏕" width="42" height="42"> | 変更なし |
| [䕝 `U+455D`](glyph-records/27.md#u455d) | <img src="glyph-records/forms/455d-seiji.svg" alt="一点明朝正字の䕝" width="42" height="42"> | <img src="glyph-records/forms/455d.svg" alt="馬酔木明朝 2.007 の䕝" width="42" height="42"> | 変更なし |
| [䕝 `U+2F9AE`](glyph-records/27.md#u2f9ae) | 未収録 | <img src="glyph-records/forms/2f9ae.svg" alt="馬酔木明朝 2.007 の䕝" width="42" height="42"> | 変更なし |
| [䧦 `U+49E6`](glyph-records/27.md#u49e6) | <img src="glyph-records/forms/49e6-seiji.svg" alt="一点明朝正字の䧦" width="42" height="42"> | <img src="glyph-records/forms/49e6.svg" alt="馬酔木明朝 2.007 の䧦" width="42" height="42"> | <img src="glyph-records/forms/49e6-next.svg" alt="䧦の2.008の字形" width="42" height="42"> |
| [䧦 `U+2F9F2`](glyph-records/27.md#u2f9f2) | 未収録 | <img src="glyph-records/forms/2f9f2.svg" alt="馬酔木明朝 2.007 の䧦" width="42" height="42"> | <img src="glyph-records/forms/49e6-next.svg" alt="䧦の2.008の字形" width="42" height="42"> |
| [䩮 `U+4A6E`](glyph-records/27.md#u4a6e) | <img src="glyph-records/forms/4a6e-seiji.svg" alt="一点明朝正字の䩮" width="42" height="42"> | <img src="glyph-records/forms/4a6e.svg" alt="馬酔木明朝 2.007 の䩮" width="42" height="42"> | <img src="glyph-records/forms/4a6e-next.svg" alt="䩮の2.008の字形" width="42" height="42"> |
| [䩮 `U+2F9F8`](glyph-records/27.md#u2f9f8) | 未収録 | <img src="glyph-records/forms/2f9f8.svg" alt="馬酔木明朝 2.007 の䩮" width="42" height="42"> | <img src="glyph-records/forms/4a6e-next.svg" alt="䩮の2.008の字形" width="42" height="42"> |
| [䬳 `U+4B33`](glyph-records/27.md#u4b33) | <img src="glyph-records/forms/4b33-seiji.svg" alt="一点明朝正字の䬳" width="42" height="42"> | <img src="glyph-records/forms/4b33.svg" alt="馬酔木明朝 2.007 の䬳" width="42" height="42"> | <img src="glyph-records/forms/4b33-next.svg" alt="䬳の2.008の字形" width="42" height="42"> |
| [䬳 `U+2FA03`](glyph-records/27.md#u2fa03) | 未収録 | <img src="glyph-records/forms/2fa03.svg" alt="馬酔木明朝 2.007 の䬳" width="42" height="42"> | <img src="glyph-records/forms/4b33-next.svg" alt="䬳の2.008の字形" width="42" height="42"> |
| [𩬰 `U+29B30`](glyph-records/27.md#u29b30) | <img src="glyph-records/forms/29b30-seiji.svg" alt="一点明朝正字の𩬰" width="42" height="42"> | <img src="glyph-records/forms/29b30.svg" alt="馬酔木明朝 2.007 の𩬰" width="42" height="42"> | 変更なし |
| [𩬰 `U+2FA09`](glyph-records/27.md#u2fa09) | 未収録 | <img src="glyph-records/forms/2fa09.svg" alt="馬酔木明朝 2.007 の𩬰" width="42" height="42"> | 変更なし |

[続けて読む　28](glyph-records/28.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [䐋 `U+440B`](glyph-records/28.md#u440b) | <img src="glyph-records/forms/440b-seiji.svg" alt="一点明朝正字の䐋" width="42" height="42"> | <img src="glyph-records/forms/440b.svg" alt="馬酔木明朝 2.007 の䐋" width="42" height="42"> | <img src="glyph-records/forms/440b-next.svg" alt="䐋の2.008の字形" width="42" height="42"> |
| [䐋 `U+2F984`](glyph-records/28.md#u2f984) | 未収録 | <img src="glyph-records/forms/2f984.svg" alt="馬酔木明朝 2.007 の䐋" width="42" height="42"> | <img src="glyph-records/forms/440b-next.svg" alt="䐋の2.008の字形" width="42" height="42"> |
| [䚾 `U+46BE`](glyph-records/28.md#u46be) | <img src="glyph-records/forms/46be-seiji.svg" alt="一点明朝正字の䚾" width="42" height="42"> | <img src="glyph-records/forms/46be.svg" alt="馬酔木明朝 2.007 の䚾" width="42" height="42"> | <img src="glyph-records/forms/46be-next.svg" alt="䚾の2.008の字形" width="42" height="42"> |
| [䚾 `U+2F9CD`](glyph-records/28.md#u2f9cd) | 未収録 | <img src="glyph-records/forms/2f9cd.svg" alt="馬酔木明朝 2.007 の䚾" width="42" height="42"> | <img src="glyph-records/forms/46be-next.svg" alt="䚾の2.008の字形" width="42" height="42"> |
| [𦖨 `U+265A8`](glyph-records/28.md#u265a8) | <img src="glyph-records/forms/265a8-seiji.svg" alt="一点明朝正字の𦖨" width="42" height="42"> | <img src="glyph-records/forms/265a8.svg" alt="馬酔木明朝 2.007 の𦖨" width="42" height="42"> | 変更なし |
| [𦖨 `U+2F97E`](glyph-records/28.md#u2f97e) | 未収録 | <img src="glyph-records/forms/2f97e.svg" alt="馬酔木明朝 2.007 の𦖨" width="42" height="42"> | 変更なし |
| [頋 `U+980B`](glyph-records/28.md#u980b) | <img src="glyph-records/forms/980b-seiji.svg" alt="一点明朝正字の頋" width="42" height="42"> | <img src="glyph-records/forms/980b.svg" alt="馬酔木明朝 2.007 の頋" width="42" height="42"> | 変更なし |
| [頋 `U+FACB`](glyph-records/28.md#ufacb) | 未収録 | <img src="glyph-records/forms/facb.svg" alt="馬酔木明朝 2.007 の頋" width="42" height="42"> | 変更なし |
| [頋 `U+2F9FE`](glyph-records/28.md#u2f9fe) | 未収録 | <img src="glyph-records/forms/2f9fe.svg" alt="馬酔木明朝 2.007 の頋" width="42" height="42"> | 変更なし |
| [頋 `U+2F9FF`](glyph-records/28.md#u2f9ff) | 未収録 | <img src="glyph-records/forms/2f9ff.svg" alt="馬酔木明朝 2.007 の頋" width="42" height="42"> | 変更なし |
| [𧥦 `U+27966`](glyph-records/28.md#u27966) | <img src="glyph-records/forms/27966-seiji.svg" alt="一点明朝正字の𧥦" width="42" height="42"> | <img src="glyph-records/forms/27966.svg" alt="馬酔木明朝 2.007 の𧥦" width="42" height="42"> | 変更なし |
| [𧥦 `U+2F9CC`](glyph-records/28.md#u2f9cc) | 未収録 | <img src="glyph-records/forms/2f9cc.svg" alt="馬酔木明朝 2.007 の𧥦" width="42" height="42"> | 変更なし |
| [峀 `U+5CC0`](glyph-records/28.md#u5cc0) | <img src="glyph-records/forms/5cc0-seiji.svg" alt="一点明朝正字の峀" width="42" height="42"> | <img src="glyph-records/forms/5cc0.svg" alt="馬酔木明朝 2.007 の峀" width="42" height="42"> | 変更なし |
| [峀 `U+2F879`](glyph-records/28.md#u2f879) | 未収録 | <img src="glyph-records/forms/2f879.svg" alt="馬酔木明朝 2.007 の峀" width="42" height="42"> | 変更なし |
| [㴳 `U+3D33`](glyph-records/28.md#u3d33) | <img src="glyph-records/forms/3d33-seiji.svg" alt="一点明朝正字の㴳" width="42" height="42"> | <img src="glyph-records/forms/3d33.svg" alt="馬酔木明朝 2.007 の㴳" width="42" height="42"> | 変更なし |
| [㴳 `U+2F90A`](glyph-records/28.md#u2f90a) | 未収録 | <img src="glyph-records/forms/2f90a.svg" alt="馬酔木明朝 2.007 の㴳" width="42" height="42"> | 変更なし |
| [咞 `U+549E`](glyph-records/28.md#u549e) | <img src="glyph-records/forms/549e-seiji.svg" alt="一点明朝正字の咞" width="42" height="42"> | <img src="glyph-records/forms/549e.svg" alt="馬酔木明朝 2.007 の咞" width="42" height="42"> | <img src="glyph-records/forms/549e-next.svg" alt="咞の2.008の字形" width="42" height="42"> |
| [咞 `U+2F83C`](glyph-records/28.md#u2f83c) | 未収録 | <img src="glyph-records/forms/2f83c.svg" alt="馬酔木明朝 2.007 の咞" width="42" height="42"> | <img src="glyph-records/forms/549e-next.svg" alt="咞の2.008の字形" width="42" height="42"> |
| [𠄢 `U+20122`](glyph-records/28.md#u20122) | <img src="glyph-records/forms/20122-seiji.svg" alt="一点明朝正字の𠄢" width="42" height="42"> | <img src="glyph-records/forms/20122.svg" alt="馬酔木明朝 2.007 の𠄢" width="42" height="42"> | <img src="glyph-records/forms/20122-next.svg" alt="𠄢の2.008の字形" width="42" height="42"> |
| [𠄢 `U+2F803`](glyph-records/28.md#u2f803) | 未収録 | <img src="glyph-records/forms/2f803.svg" alt="馬酔木明朝 2.007 の𠄢" width="42" height="42"> | <img src="glyph-records/forms/20122-next.svg" alt="𠄢の2.008の字形" width="42" height="42"> |
| [𪊑 `U+2A291`](glyph-records/28.md#u2a291) | <img src="glyph-records/forms/2a291-seiji.svg" alt="一点明朝正字の𪊑" width="42" height="42"> | <img src="glyph-records/forms/2a291.svg" alt="馬酔木明朝 2.007 の𪊑" width="42" height="42"> | <img src="glyph-records/forms/2a291-next.svg" alt="𪊑の2.008の字形" width="42" height="42"> |
| [𪊑 `U+2FA14`](glyph-records/28.md#u2fa14) | 未収録 | <img src="glyph-records/forms/2fa14.svg" alt="馬酔木明朝 2.007 の𪊑" width="42" height="42"> | <img src="glyph-records/forms/2a291-next.svg" alt="𪊑の2.008の字形" width="42" height="42"> |

[続けて読む　29](glyph-records/29.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [𠔜 `U+2051C`](glyph-records/29.md#u2051c) | <img src="glyph-records/forms/2051c-seiji.svg" alt="一点明朝正字の𠔜" width="42" height="42"> | <img src="glyph-records/forms/2051c.svg" alt="馬酔木明朝 2.007 の𠔜" width="42" height="42"> | 変更なし |
| [𠔜 `U+2F812`](glyph-records/29.md#u2f812) | 未収録 | <img src="glyph-records/forms/2f812.svg" alt="馬酔木明朝 2.007 の𠔜" width="42" height="42"> | 変更なし |
| [𤾡 `U+24FA1`](glyph-records/29.md#u24fa1) | <img src="glyph-records/forms/24fa1-seiji.svg" alt="一点明朝正字の𤾡" width="42" height="42"> | <img src="glyph-records/forms/24fa1.svg" alt="馬酔木明朝 2.007 の𤾡" width="42" height="42"> | 変更なし |
| [𤾡 `U+2F93B`](glyph-records/29.md#u2f93b) | 未収録 | <img src="glyph-records/forms/2f93b.svg" alt="馬酔木明朝 2.007 の𤾡" width="42" height="42"> | 変更なし |
| [𤾸 `U+24FB8`](glyph-records/29.md#u24fb8) | <img src="glyph-records/forms/24fb8-seiji.svg" alt="一点明朝正字の𤾸" width="42" height="42"> | <img src="glyph-records/forms/24fb8.svg" alt="馬酔木明朝 2.007 の𤾸" width="42" height="42"> | 変更なし |
| [𤾸 `U+2F93C`](glyph-records/29.md#u2f93c) | 未収録 | <img src="glyph-records/forms/2f93c.svg" alt="馬酔木明朝 2.007 の𤾸" width="42" height="42"> | 変更なし |
| [𥄳 `U+25133`](glyph-records/29.md#u25133) | <img src="glyph-records/forms/25133-seiji.svg" alt="一点明朝正字の𥄳" width="42" height="42"> | <img src="glyph-records/forms/25133.svg" alt="馬酔木明朝 2.007 の𥄳" width="42" height="42"> | 変更なし |
| [𥄳 `U+2F944`](glyph-records/29.md#u2f944) | 未収録 | <img src="glyph-records/forms/2f944.svg" alt="馬酔木明朝 2.007 の𥄳" width="42" height="42"> | 変更なし |
| [𥲀 `U+25C80`](glyph-records/29.md#u25c80) | <img src="glyph-records/forms/25c80-seiji.svg" alt="一点明朝正字の𥲀" width="42" height="42"> | <img src="glyph-records/forms/25c80.svg" alt="馬酔木明朝 2.007 の𥲀" width="42" height="42"> | 変更なし |
| [𥲀 `U+2F965`](glyph-records/29.md#u2f965) | 未収録 | <img src="glyph-records/forms/2f965.svg" alt="馬酔木明朝 2.007 の𥲀" width="42" height="42"> | 変更なし |
| [𦓚 `U+264DA`](glyph-records/29.md#u264da) | <img src="glyph-records/forms/264da-seiji.svg" alt="一点明朝正字の𦓚" width="42" height="42"> | <img src="glyph-records/forms/264da.svg" alt="馬酔木明朝 2.007 の𦓚" width="42" height="42"> | <img src="glyph-records/forms/264da-next.svg" alt="𦓚の2.008の字形" width="42" height="42"> |
| [𦓚 `U+2F97B`](glyph-records/29.md#u2f97b) | 未収録 | <img src="glyph-records/forms/2f97b.svg" alt="馬酔木明朝 2.007 の𦓚" width="42" height="42"> | <img src="glyph-records/forms/264da-next.svg" alt="𦓚の2.008の字形" width="42" height="42"> |
| [𦰶 `U+26C36`](glyph-records/29.md#u26c36) | <img src="glyph-records/forms/26c36-seiji.svg" alt="一点明朝正字の𦰶" width="42" height="42"> | <img src="glyph-records/forms/26c36.svg" alt="馬酔木明朝 2.007 の𦰶" width="42" height="42"> | <img src="glyph-records/forms/26c36-next.svg" alt="𦰶の2.008の字形" width="42" height="42"> |
| [𦰶 `U+2F9A4`](glyph-records/29.md#u2f9a4) | 未収録 | <img src="glyph-records/forms/2f9a4.svg" alt="馬酔木明朝 2.007 の𦰶" width="42" height="42"> | <img src="glyph-records/forms/26c36-next.svg" alt="𦰶の2.008の字形" width="42" height="42"> |
| [𧲨 `U+27CA8`](glyph-records/29.md#u27ca8) | <img src="glyph-records/forms/27ca8-seiji.svg" alt="一点明朝正字の𧲨" width="42" height="42"> | <img src="glyph-records/forms/27ca8.svg" alt="馬酔木明朝 2.007 の𧲨" width="42" height="42"> | <img src="glyph-records/forms/27ca8-next.svg" alt="𧲨の2.008の字形" width="42" height="42"> |
| [𧲨 `U+2F9D3`](glyph-records/29.md#u2f9d3) | 未収録 | <img src="glyph-records/forms/2f9d3.svg" alt="馬酔木明朝 2.007 の𧲨" width="42" height="42"> | <img src="glyph-records/forms/27ca8-next.svg" alt="𧲨の2.008の字形" width="42" height="42"> |
| [𩅅 `U+29145`](glyph-records/29.md#u29145) | <img src="glyph-records/forms/29145-seiji.svg" alt="一点明朝正字の𩅅" width="42" height="42"> | <img src="glyph-records/forms/29145.svg" alt="馬酔木明朝 2.007 の𩅅" width="42" height="42"> | 変更なし |
| [𩅅 `U+2F9F6`](glyph-records/29.md#u2f9f6) | 未収録 | <img src="glyph-records/forms/2f9f6.svg" alt="馬酔木明朝 2.007 の𩅅" width="42" height="42"> | 変更なし |
| [𩇟 `U+291DF`](glyph-records/29.md#u291df) | <img src="glyph-records/forms/291df-seiji.svg" alt="一点明朝正字の𩇟" width="42" height="42"> | <img src="glyph-records/forms/291df.svg" alt="馬酔木明朝 2.007 の𩇟" width="42" height="42"> | 変更なし |
| [𩇟 `U+2F81C`](glyph-records/29.md#u2f81c) | 未収録 | <img src="glyph-records/forms/2f81c.svg" alt="馬酔木明朝 2.007 の𩇟" width="42" height="42"> | 変更なし |

[続けて読む　30](glyph-records/30.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [龎 `U+9F8E`](glyph-records/30.md#u9f8e) | <img src="glyph-records/forms/9f8e-seiji.svg" alt="一点明朝正字の龎" width="42" height="42"> | <img src="glyph-records/forms/9f8e.svg" alt="馬酔木明朝 2.007 の龎" width="42" height="42"> | 変更なし |
| [龎 `U+FAD9`](glyph-records/30.md#ufad9) | 未収録 | <img src="glyph-records/forms/fad9.svg" alt="馬酔木明朝 2.007 の龎" width="42" height="42"> | 変更なし |
| [𠨬 `U+20A2C`](glyph-records/30.md#u20a2c) | <img src="glyph-records/forms/20a2c-seiji.svg" alt="一点明朝正字の𠨬" width="42" height="42"> | <img src="glyph-records/forms/20a2c.svg" alt="馬酔木明朝 2.007 の𠨬" width="42" height="42"> | <img src="glyph-records/forms/20a2c-next.svg" alt="𠨬の2.008の字形" width="42" height="42"> |
| [𠨬 `U+2F834`](glyph-records/30.md#u2f834) | 未収録 | <img src="glyph-records/forms/2f834.svg" alt="馬酔木明朝 2.007 の𠨬" width="42" height="42"> | <img src="glyph-records/forms/20a2c-next.svg" alt="𠨬の2.008の字形" width="42" height="42"> |
| [𡓤 `U+214E4`](glyph-records/30.md#u214e4) | <img src="glyph-records/forms/214e4-seiji.svg" alt="一点明朝正字の𡓤" width="42" height="42"> | <img src="glyph-records/forms/214e4.svg" alt="馬酔木明朝 2.007 の𡓤" width="42" height="42"> | <img src="glyph-records/forms/214e4-next.svg" alt="𡓤の2.008の字形" width="42" height="42"> |
| [𡓤 `U+2F859`](glyph-records/30.md#u2f859) | 未収録 | <img src="glyph-records/forms/2f859.svg" alt="馬酔木明朝 2.007 の𡓤" width="42" height="42"> | <img src="glyph-records/forms/214e4-next.svg" alt="𡓤の2.008の字形" width="42" height="42"> |
| [𣊸 `U+232B8`](glyph-records/30.md#u232b8) | <img src="glyph-records/forms/232b8-seiji.svg" alt="一点明朝正字の𣊸" width="42" height="42"> | <img src="glyph-records/forms/232b8.svg" alt="馬酔木明朝 2.007 の𣊸" width="42" height="42"> | <img src="glyph-records/forms/232b8-next.svg" alt="𣊸の2.008の字形" width="42" height="42"> |
| [𣊸 `U+2F897`](glyph-records/30.md#u2f897) | 未収録 | <img src="glyph-records/forms/2f897.svg" alt="馬酔木明朝 2.007 の𣊸" width="42" height="42"> | <img src="glyph-records/forms/232b8-next.svg" alt="𣊸の2.008の字形" width="42" height="42"> |
| [𣢧 `U+238A7`](glyph-records/30.md#u238a7) | <img src="glyph-records/forms/238a7-seiji.svg" alt="一点明朝正字の𣢧" width="42" height="42"> | <img src="glyph-records/forms/238a7.svg" alt="馬酔木明朝 2.007 の𣢧" width="42" height="42"> | <img src="glyph-records/forms/238a7-next.svg" alt="𣢧の2.008の字形" width="42" height="42"> |
| [𣢧 `U+2F8F0`](glyph-records/30.md#u2f8f0) | 未収録 | <img src="glyph-records/forms/2f8f0.svg" alt="馬酔木明朝 2.007 の𣢧" width="42" height="42"> | <img src="glyph-records/forms/238a7-next.svg" alt="𣢧の2.008の字形" width="42" height="42"> |
| [𥮫 `U+25BAB`](glyph-records/30.md#u25bab) | <img src="glyph-records/forms/25bab-seiji.svg" alt="一点明朝正字の𥮫" width="42" height="42"> | <img src="glyph-records/forms/25bab.svg" alt="馬酔木明朝 2.007 の𥮫" width="42" height="42"> | <img src="glyph-records/forms/25bab-next.svg" alt="𥮫の2.008の字形" width="42" height="42"> |
| [𥮫 `U+2F961`](glyph-records/30.md#u2f961) | 未収録 | <img src="glyph-records/forms/2f961.svg" alt="馬酔木明朝 2.007 の𥮫" width="42" height="42"> | <img src="glyph-records/forms/25bab-next.svg" alt="𥮫の2.008の字形" width="42" height="42"> |
| [𦋙 `U+262D9`](glyph-records/30.md#u262d9) | <img src="glyph-records/forms/262d9-seiji.svg" alt="一点明朝正字の𦋙" width="42" height="42"> | <img src="glyph-records/forms/262d9.svg" alt="馬酔木明朝 2.007 の𦋙" width="42" height="42"> | 変更なし |
| [𦋙 `U+2F975`](glyph-records/30.md#u2f975) | 未収録 | <img src="glyph-records/forms/2f975.svg" alt="馬酔木明朝 2.007 の𦋙" width="42" height="42"> | 変更なし |
| [𦬼 `U+26B3C`](glyph-records/30.md#u26b3c) | <img src="glyph-records/forms/26b3c-seiji.svg" alt="一点明朝正字の𦬼" width="42" height="42"> | <img src="glyph-records/forms/26b3c.svg" alt="馬酔木明朝 2.007 の𦬼" width="42" height="42"> | 変更なし |
| [𦬼 `U+2F997`](glyph-records/30.md#u2f997) | 未収録 | <img src="glyph-records/forms/2f997.svg" alt="馬酔木明朝 2.007 の𦬼" width="42" height="42"> | 変更なし |
| [𧏊 `U+273CA`](glyph-records/30.md#u273ca) | <img src="glyph-records/forms/273ca-seiji.svg" alt="一点明朝正字の𧏊" width="42" height="42"> | <img src="glyph-records/forms/273ca.svg" alt="馬酔木明朝 2.007 の𧏊" width="42" height="42"> | <img src="glyph-records/forms/273ca-next.svg" alt="𧏊の2.008の字形" width="42" height="42"> |
| [𧏊 `U+2F9AB`](glyph-records/30.md#u2f9ab) | 未収録 | <img src="glyph-records/forms/2f9ab.svg" alt="馬酔木明朝 2.007 の𧏊" width="42" height="42"> | <img src="glyph-records/forms/273ca-next.svg" alt="𧏊の2.008の字形" width="42" height="42"> |
| [𨜮 `U+2872E`](glyph-records/30.md#u2872e) | <img src="glyph-records/forms/2872e-seiji.svg" alt="一点明朝正字の𨜮" width="42" height="42"> | <img src="glyph-records/forms/2872e.svg" alt="馬酔木明朝 2.007 の𨜮" width="42" height="42"> | <img src="glyph-records/forms/2872e-next.svg" alt="𨜮の2.008の字形" width="42" height="42"> |
| [𨜮 `U+2F9E5`](glyph-records/30.md#u2f9e5) | 未収録 | <img src="glyph-records/forms/2f9e5.svg" alt="馬酔木明朝 2.007 の𨜮" width="42" height="42"> | <img src="glyph-records/forms/2872e-next.svg" alt="𨜮の2.008の字形" width="42" height="42"> |

[続けて読む　31](glyph-records/31.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [䌤 `U+4324`](glyph-records/31.md#u4324) | <img src="glyph-records/forms/4324-seiji.svg" alt="一点明朝正字の䌤" width="42" height="42"> | <img src="glyph-records/forms/4324.svg" alt="馬酔木明朝 2.007 の䌤" width="42" height="42"> | 変更なし |
| [翑 `U+7FD1`](glyph-records/31.md#u7fd1) | <img src="glyph-records/forms/7fd1-seiji.svg" alt="一点明朝正字の翑" width="42" height="42"> | <img src="glyph-records/forms/7fd1.svg" alt="馬酔木明朝 2.007 の翑" width="42" height="42"> | 変更なし |
| [蠈 `U+8808`](glyph-records/31.md#u8808) | <img src="glyph-records/forms/8808-seiji.svg" alt="一点明朝正字の蠈" width="42" height="42"> | <img src="glyph-records/forms/8808.svg" alt="馬酔木明朝 2.007 の蠈" width="42" height="42"> | 変更なし |
| [鯓 `U+9BD3`](glyph-records/31.md#u9bd3) | <img src="glyph-records/forms/9bd3-seiji.svg" alt="一点明朝正字の鯓" width="42" height="42"> | <img src="glyph-records/forms/9bd3.svg" alt="馬酔木明朝 2.007 の鯓" width="42" height="42"> | 変更なし |
| [𠺗 `U+20E97`](glyph-records/31.md#u20e97) | <img src="glyph-records/forms/20e97-seiji.svg" alt="一点明朝正字の𠺗" width="42" height="42"> | <img src="glyph-records/forms/20e97.svg" alt="馬酔木明朝 2.007 の𠺗" width="42" height="42"> | 変更なし |
| [𡀗 `U+21017`](glyph-records/31.md#u21017) | <img src="glyph-records/forms/21017-seiji.svg" alt="一点明朝正字の𡀗" width="42" height="42"> | <img src="glyph-records/forms/21017.svg" alt="馬酔木明朝 2.007 の𡀗" width="42" height="42"> | 変更なし |
| [𡺸 `U+21EB8`](glyph-records/31.md#u21eb8) | <img src="glyph-records/forms/21eb8-seiji.svg" alt="一点明朝正字の𡺸" width="42" height="42"> | <img src="glyph-records/forms/21eb8.svg" alt="馬酔木明朝 2.007 の𡺸" width="42" height="42"> | 変更なし |
| [𤿎 `U+24FCE`](glyph-records/31.md#u24fce) | <img src="glyph-records/forms/24fce-seiji.svg" alt="一点明朝正字の𤿎" width="42" height="42"> | <img src="glyph-records/forms/24fce.svg" alt="馬酔木明朝 2.007 の𤿎" width="42" height="42"> | <img src="glyph-records/forms/24fce-next.svg" alt="𤿎の2.008の字形" width="42" height="42"> |
| [𥕐 `U+25550`](glyph-records/31.md#u25550) | <img src="glyph-records/forms/25550-seiji.svg" alt="一点明朝正字の𥕐" width="42" height="42"> | <img src="glyph-records/forms/25550.svg" alt="馬酔木明朝 2.007 の𥕐" width="42" height="42"> | 変更なし |
| [𪕱 `U+2A571`](glyph-records/31.md#u2a571) | <img src="glyph-records/forms/2a571-seiji.svg" alt="一点明朝正字の𪕱" width="42" height="42"> | <img src="glyph-records/forms/2a571.svg" alt="馬酔木明朝 2.007 の𪕱" width="42" height="42"> | <img src="glyph-records/forms/2a571-next.svg" alt="𪕱の2.008の字形" width="42" height="42"> |

[続けて読む　32](glyph-records/32.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [䇿 `U+41FF`](glyph-records/32.md#u41ff) | <img src="glyph-records/forms/41ff-seiji.svg" alt="一点明朝正字の䇿" width="42" height="42"> | <img src="glyph-records/forms/41ff.svg" alt="馬酔木明朝 2.007 の䇿" width="42" height="42"> | 変更なし |
| [瑘 `U+7458`](glyph-records/32.md#u7458) | <img src="glyph-records/forms/7458-seiji.svg" alt="一点明朝正字の瑘" width="42" height="42"> | <img src="glyph-records/forms/7458.svg" alt="馬酔木明朝 2.007 の瑘" width="42" height="42"> | <img src="glyph-records/forms/7458-next.svg" alt="瑘の2.008の字形" width="42" height="42"> |
| [盽 `U+76FD`](glyph-records/32.md#u76fd) | <img src="glyph-records/forms/76fd-seiji.svg" alt="一点明朝正字の盽" width="42" height="42"> | <img src="glyph-records/forms/76fd.svg" alt="馬酔木明朝 2.007 の盽" width="42" height="42"> | <img src="glyph-records/forms/76fd-next.svg" alt="盽の2.008の字形" width="42" height="42"> |
| [磵 `U+78F5`](glyph-records/32.md#u78f5) | <img src="glyph-records/forms/78f5-seiji.svg" alt="一点明朝正字の磵" width="42" height="42"> | <img src="glyph-records/forms/78f5.svg" alt="馬酔木明朝 2.007 の磵" width="42" height="42"> | <img src="glyph-records/forms/78f5-next.svg" alt="磵の2.008の字形" width="42" height="42"> |
| [𡃤 `U+210E4`](glyph-records/32.md#u210e4) | <img src="glyph-records/forms/210e4-seiji.svg" alt="一点明朝正字の𡃤" width="42" height="42"> | <img src="glyph-records/forms/210e4.svg" alt="馬酔木明朝 2.007 の𡃤" width="42" height="42"> | <img src="glyph-records/forms/210e4-next.svg" alt="𡃤の2.008の字形" width="42" height="42"> |
| [𡚁 `U+21681`](glyph-records/32.md#u21681) | <img src="glyph-records/forms/21681-seiji.svg" alt="一点明朝正字の𡚁" width="42" height="42"> | <img src="glyph-records/forms/21681.svg" alt="馬酔木明朝 2.007 の𡚁" width="42" height="42"> | <img src="glyph-records/forms/21681-next.svg" alt="𡚁の2.008の字形" width="42" height="42"> |
| [𡥅 `U+21945`](glyph-records/32.md#u21945) | <img src="glyph-records/forms/21945-seiji.svg" alt="一点明朝正字の𡥅" width="42" height="42"> | <img src="glyph-records/forms/21945.svg" alt="馬酔木明朝 2.007 の𡥅" width="42" height="42"> | <img src="glyph-records/forms/21945-next.svg" alt="𡥅の2.008の字形" width="42" height="42"> |
| [𥦽 `U+259BD`](glyph-records/32.md#u259bd) | <img src="glyph-records/forms/259bd-seiji.svg" alt="一点明朝正字の𥦽" width="42" height="42"> | <img src="glyph-records/forms/259bd.svg" alt="馬酔木明朝 2.007 の𥦽" width="42" height="42"> | <img src="glyph-records/forms/259bd-next.svg" alt="𥦽の2.008の字形" width="42" height="42"> |
| [𨈭 `U+2822D`](glyph-records/32.md#u2822d) | <img src="glyph-records/forms/2822d-seiji.svg" alt="一点明朝正字の𨈭" width="42" height="42"> | <img src="glyph-records/forms/2822d.svg" alt="馬酔木明朝 2.007 の𨈭" width="42" height="42"> | <img src="glyph-records/forms/2822d-next.svg" alt="𨈭の2.008の字形" width="42" height="42"> |
| [𫾻 `U+2BFBB`](glyph-records/32.md#u2bfbb) | <img src="glyph-records/forms/2bfbb-seiji.svg" alt="一点明朝正字の𫾻" width="42" height="42"> | <img src="glyph-records/forms/2bfbb.svg" alt="馬酔木明朝 2.007 の𫾻" width="42" height="42"> | <img src="glyph-records/forms/2bfbb-next.svg" alt="𫾻の2.008の字形" width="42" height="42"> |

[続けて読む　33](glyph-records/33.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [䞇 `U+4787`](glyph-records/33.md#u4787) | <img src="glyph-records/forms/4787-seiji.svg" alt="一点明朝正字の䞇" width="42" height="42"> | <img src="glyph-records/forms/4787.svg" alt="馬酔木明朝 2.007 の䞇" width="42" height="42"> | 変更なし |
| [𨜟 `U+2871F`](glyph-records/33.md#u2871f) | <img src="glyph-records/forms/2871f-seiji.svg" alt="一点明朝正字の𨜟" width="42" height="42"> | <img src="glyph-records/forms/2871f.svg" alt="馬酔木明朝 2.007 の𨜟" width="42" height="42"> | 変更なし |
| [𩳦 `U+29CE6`](glyph-records/33.md#u29ce6) | <img src="glyph-records/forms/29ce6-seiji.svg" alt="一点明朝正字の𩳦" width="42" height="42"> | <img src="glyph-records/forms/29ce6.svg" alt="馬酔木明朝 2.007 の𩳦" width="42" height="42"> | 変更なし |
| [𫝂 `U+2B742`](glyph-records/33.md#u2b742) | <img src="glyph-records/forms/2b742-seiji.svg" alt="一点明朝正字の𫝂" width="42" height="42"> | <img src="glyph-records/forms/2b742.svg" alt="馬酔木明朝 2.007 の𫝂" width="42" height="42"> | 変更なし |
| [𫝹 `U+2B779`](glyph-records/33.md#u2b779) | <img src="glyph-records/forms/2b779-seiji.svg" alt="一点明朝正字の𫝹" width="42" height="42"> | <img src="glyph-records/forms/2b779.svg" alt="馬酔木明朝 2.007 の𫝹" width="42" height="42"> | 変更なし |
| [𬏣 `U+2C3E3`](glyph-records/33.md#u2c3e3) | <img src="glyph-records/forms/2c3e3-seiji.svg" alt="一点明朝正字の𬏣" width="42" height="42"> | <img src="glyph-records/forms/2c3e3.svg" alt="馬酔木明朝 2.007 の𬏣" width="42" height="42"> | 変更なし |
| [𭽸 `U+2DF78`](glyph-records/33.md#u2df78) | <img src="glyph-records/forms/2df78-seiji.svg" alt="一点明朝正字の𭽸" width="42" height="42"> | <img src="glyph-records/forms/2df78.svg" alt="馬酔木明朝 2.007 の𭽸" width="42" height="42"> | 変更なし |
| [䔵 `U+4535`](glyph-records/33.md#u4535) | <img src="glyph-records/forms/4535-seiji.svg" alt="一点明朝正字の䔵" width="42" height="42"> | <img src="glyph-records/forms/4535.svg" alt="馬酔木明朝 2.007 の䔵" width="42" height="42"> | <img src="glyph-records/forms/4535-next.svg" alt="䔵の2.008の字形" width="42" height="42"> |
| [蕳 `U+8573`](glyph-records/33.md#u8573) | <img src="glyph-records/forms/8573-seiji.svg" alt="一点明朝正字の蕳" width="42" height="42"> | <img src="glyph-records/forms/8573.svg" alt="馬酔木明朝 2.007 の蕳" width="42" height="42"> | <img src="glyph-records/forms/8573-next.svg" alt="蕳の2.008の字形" width="42" height="42"> |
| [𡉏 `U+2124F`](glyph-records/33.md#u2124f) | <img src="glyph-records/forms/2124f-seiji.svg" alt="一点明朝正字の𡉏" width="42" height="42"> | <img src="glyph-records/forms/2124f.svg" alt="馬酔木明朝 2.007 の𡉏" width="42" height="42"> | <img src="glyph-records/forms/2124f-next.svg" alt="𡉏の2.008の字形" width="42" height="42"> |

[続けて読む　34](glyph-records/34.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [䗹 `U+45F9`](glyph-records/34.md#u45f9) | <img src="glyph-records/forms/45f9-seiji.svg" alt="一点明朝正字の䗹" width="42" height="42"> | <img src="glyph-records/forms/45f9.svg" alt="馬酔木明朝 2.007 の䗹" width="42" height="42"> | 変更なし |
| [䗹 `U+2F9C2`](glyph-records/34.md#u2f9c2) | 未収録 | <img src="glyph-records/forms/2f9c2.svg" alt="馬酔木明朝 2.007 の䗹" width="42" height="42"> | 変更なし |
| [塜 `U+585C`](glyph-records/34.md#u585c) | <img src="glyph-records/forms/585c-seiji.svg" alt="一点明朝正字の塜" width="42" height="42"> | <img src="glyph-records/forms/585c.svg" alt="馬酔木明朝 2.007 の塜" width="42" height="42"> | <img src="glyph-records/forms/585c-next.svg" alt="塜の2.008の字形" width="42" height="42"> |
| [綘 `U+7D98`](glyph-records/34.md#u7d98) | <img src="glyph-records/forms/7d98-seiji.svg" alt="一点明朝正字の綘" width="42" height="42"> | <img src="glyph-records/forms/7d98.svg" alt="馬酔木明朝 2.007 の綘" width="42" height="42"> | 変更なし |
| [苼 `U+82FC`](glyph-records/34.md#u82fc) | <img src="glyph-records/forms/82fc-seiji.svg" alt="一点明朝正字の苼" width="42" height="42"> | <img src="glyph-records/forms/82fc.svg" alt="馬酔木明朝 2.007 の苼" width="42" height="42"> | <img src="glyph-records/forms/82fc-next.svg" alt="苼の2.008の字形" width="42" height="42"> |
| [𡢳 `U+218B3`](glyph-records/34.md#u218b3) | <img src="glyph-records/forms/218b3-seiji.svg" alt="一点明朝正字の𡢳" width="42" height="42"> | <img src="glyph-records/forms/218b3.svg" alt="馬酔木明朝 2.007 の𡢳" width="42" height="42"> | 変更なし |
| [𤞵 `U+247B5`](glyph-records/34.md#u247b5) | <img src="glyph-records/forms/247b5-seiji.svg" alt="一点明朝正字の𤞵" width="42" height="42"> | <img src="glyph-records/forms/247b5.svg" alt="馬酔木明朝 2.007 の𤞵" width="42" height="42"> | 変更なし |
| [𧋬 `U+272EC`](glyph-records/34.md#u272ec) | <img src="glyph-records/forms/272ec-seiji.svg" alt="一点明朝正字の𧋬" width="42" height="42"> | <img src="glyph-records/forms/272ec.svg" alt="馬酔木明朝 2.007 の𧋬" width="42" height="42"> | 変更なし |
| [𨳯 `U+28CEF`](glyph-records/34.md#u28cef) | <img src="glyph-records/forms/28cef-seiji.svg" alt="一点明朝正字の𨳯" width="42" height="42"> | <img src="glyph-records/forms/28cef.svg" alt="馬酔木明朝 2.007 の𨳯" width="42" height="42"> | 変更なし |
| [𩗖 `U+295D6`](glyph-records/34.md#u295d6) | <img src="glyph-records/forms/295d6-seiji.svg" alt="一点明朝正字の𩗖" width="42" height="42"> | <img src="glyph-records/forms/295d6.svg" alt="馬酔木明朝 2.007 の𩗖" width="42" height="42"> | 変更なし |
| [𩬡 `U+29B21`](glyph-records/34.md#u29b21) | <img src="glyph-records/forms/29b21-seiji.svg" alt="一点明朝正字の𩬡" width="42" height="42"> | <img src="glyph-records/forms/29b21.svg" alt="馬酔木明朝 2.007 の𩬡" width="42" height="42"> | <img src="glyph-records/forms/29b21-next.svg" alt="𩬡の2.008の字形" width="42" height="42"> |

[続けて読む　35](glyph-records/35.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [婲 `U+5A72`](glyph-records/35.md#u5a72) | <img src="glyph-records/forms/5a72-seiji.svg" alt="一点明朝正字の婲" width="42" height="42"> | <img src="glyph-records/forms/5a72.svg" alt="馬酔木明朝 2.007 の婲" width="42" height="42"> | 変更なし |
| [𪫧 `U+2AAE7`](glyph-records/35.md#u2aae7) | <img src="glyph-records/forms/2aae7-seiji.svg" alt="一点明朝正字の𪫧" width="42" height="42"> | <img src="glyph-records/forms/2aae7.svg" alt="馬酔木明朝 2.007 の𪫧" width="42" height="42"> | 変更なし |
| [𫠘 `U+2B818`](glyph-records/35.md#u2b818) | <img src="glyph-records/forms/2b818-seiji.svg" alt="一点明朝正字の𫠘" width="42" height="42"> | <img src="glyph-records/forms/2b818.svg" alt="馬酔木明朝 2.007 の𫠘" width="42" height="42"> | <img src="glyph-records/forms/2b818-next.svg" alt="𫠘の2.008の字形" width="42" height="42"> |
| [𫢏 `U+2B88F`](glyph-records/35.md#u2b88f) | <img src="glyph-records/forms/2b88f-seiji.svg" alt="一点明朝正字の𫢏" width="42" height="42"> | <img src="glyph-records/forms/2b88f.svg" alt="馬酔木明朝 2.007 の𫢏" width="42" height="42"> | <img src="glyph-records/forms/2b88f-next.svg" alt="𫢏の2.008の字形" width="42" height="42"> |
| [𬄚 `U+2C11A`](glyph-records/35.md#u2c11a) | <img src="glyph-records/forms/2c11a-seiji.svg" alt="一点明朝正字の𬄚" width="42" height="42"> | <img src="glyph-records/forms/2c11a.svg" alt="馬酔木明朝 2.007 の𬄚" width="42" height="42"> | 変更なし |
| [𬅋 `U+2C14B`](glyph-records/35.md#u2c14b) | <img src="glyph-records/forms/2c14b-seiji.svg" alt="一点明朝正字の𬅋" width="42" height="42"> | <img src="glyph-records/forms/2c14b.svg" alt="馬酔木明朝 2.007 の𬅋" width="42" height="42"> | 変更なし |
| [𬵩 `U+2CD69`](glyph-records/35.md#u2cd69) | <img src="glyph-records/forms/2cd69-seiji.svg" alt="一点明朝正字の𬵩" width="42" height="42"> | <img src="glyph-records/forms/2cd69.svg" alt="馬酔木明朝 2.007 の𬵩" width="42" height="42"> | 変更なし |
| [𭖄 `U+2D584`](glyph-records/35.md#u2d584) | <img src="glyph-records/forms/2d584-seiji.svg" alt="一点明朝正字の𭖄" width="42" height="42"> | <img src="glyph-records/forms/2d584.svg" alt="馬酔木明朝 2.007 の𭖄" width="42" height="42"> | 変更なし |
| [𮯇 `U+2EBC7`](glyph-records/35.md#u2ebc7) | <img src="glyph-records/forms/2ebc7-seiji.svg" alt="一点明朝正字の𮯇" width="42" height="42"> | <img src="glyph-records/forms/2ebc7.svg" alt="馬酔木明朝 2.007 の𮯇" width="42" height="42"> | <img src="glyph-records/forms/2ebc7-next.svg" alt="𮯇の2.008の字形" width="42" height="42"> |
| [𮯎 `U+2EBCE`](glyph-records/35.md#u2ebce) | <img src="glyph-records/forms/2ebce-seiji.svg" alt="一点明朝正字の𮯎" width="42" height="42"> | <img src="glyph-records/forms/2ebce.svg" alt="馬酔木明朝 2.007 の𮯎" width="42" height="42"> | <img src="glyph-records/forms/2ebce-next.svg" alt="𮯎の2.008の字形" width="42" height="42"> |

[続けて読む　36](glyph-records/36.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [𫕟 `U+2B55F`](glyph-records/36.md#u2b55f) | <img src="glyph-records/forms/2b55f-seiji.svg" alt="一点明朝正字の𫕟" width="42" height="42"> | <img src="glyph-records/forms/2b55f.svg" alt="馬酔木明朝 2.007 の𫕟" width="42" height="42"> | <img src="glyph-records/forms/2b55f-next.svg" alt="𫕟の2.008の字形" width="42" height="42"> |

[続けて読む　37](glyph-records/37.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [𢴇 `U+22D07`](glyph-records/37.md#u22d07) | <img src="glyph-records/forms/22d07-seiji.svg" alt="一点明朝正字の𢴇" width="42" height="42"> | <img src="glyph-records/forms/22d07.svg" alt="馬酔木明朝 2.007 の𢴇" width="42" height="42"> | 変更なし |
| [𦄂 `U+26102`](glyph-records/37.md#u26102) | <img src="glyph-records/forms/26102-seiji.svg" alt="一点明朝正字の𦄂" width="42" height="42"> | <img src="glyph-records/forms/26102.svg" alt="馬酔木明朝 2.007 の𦄂" width="42" height="42"> | <img src="glyph-records/forms/26102-next.svg" alt="𦄂の2.008の字形" width="42" height="42"> |
| [𦼠 `U+26F20`](glyph-records/37.md#u26f20) | <img src="glyph-records/forms/26f20-seiji.svg" alt="一点明朝正字の𦼠" width="42" height="42"> | <img src="glyph-records/forms/26f20.svg" alt="馬酔木明朝 2.007 の𦼠" width="42" height="42"> | 変更なし |

[続けて読む　38](glyph-records/38.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [䔫 `U+452B`](glyph-records/38.md#u452b) | 未収録 | <img src="glyph-records/forms/452b.svg" alt="馬酔木明朝 2.007 の䔫" width="42" height="42"> | 変更なし |
| [䔫 `U+2F9A7`](glyph-records/38.md#u2f9a7) | 未収録 | <img src="glyph-records/forms/2f9a7.svg" alt="馬酔木明朝 2.007 の䔫" width="42" height="42"> | 変更なし |
| [䯻 `U+4BFB`](glyph-records/38.md#u4bfb) | 未収録 | <img src="glyph-records/forms/4bfb.svg" alt="馬酔木明朝 2.007 の䯻" width="42" height="42"> | 変更なし |
| [徚 `U+5F9A`](glyph-records/38.md#u5f9a) | 未収録 | <img src="glyph-records/forms/5f9a.svg" alt="馬酔木明朝 2.007 の徚" width="42" height="42"> | 変更なし |
| [徚 `U+2F89C`](glyph-records/38.md#u2f89c) | 未収録 | <img src="glyph-records/forms/2f89c.svg" alt="馬酔木明朝 2.007 の徚" width="42" height="42"> | 変更なし |
| [鈢 `U+9222`](glyph-records/38.md#u9222) | 未収録 | <img src="glyph-records/forms/9222.svg" alt="馬酔木明朝 2.007 の鈢" width="42" height="42"> | 変更なし |
| [𠗕 `U+205D5`](glyph-records/38.md#u205d5) | 未収録 | <img src="glyph-records/forms/205d5.svg" alt="馬酔木明朝 2.007 の𠗕" width="42" height="42"> | <img src="glyph-records/forms/205d5-next.svg" alt="𠗕の2.008の字形" width="42" height="42"> |
| [𠼅 `U+20F05`](glyph-records/38.md#u20f05) | 未収録 | <img src="glyph-records/forms/20f05.svg" alt="馬酔木明朝 2.007 の𠼅" width="42" height="42"> | <img src="glyph-records/forms/20f05-next.svg" alt="𠼅の2.008の字形" width="42" height="42"> |
| [𡁱 `U+21071`](glyph-records/38.md#u21071) | 未収録 | <img src="glyph-records/forms/21071.svg" alt="馬酔木明朝 2.007 の𡁱" width="42" height="42"> | 変更なし |
| [𡛪 `U+216EA`](glyph-records/38.md#u216ea) | 未収録 | <img src="glyph-records/forms/216ea.svg" alt="馬酔木明朝 2.007 の𡛪" width="42" height="42"> | 変更なし |
| [𡛪 `U+2F861`](glyph-records/38.md#u2f861) | 未収録 | <img src="glyph-records/forms/2f861.svg" alt="馬酔木明朝 2.007 の𡛪" width="42" height="42"> | 変更なし |
| [𡵧 `U+21D67`](glyph-records/38.md#u21d67) | 未収録 | <img src="glyph-records/forms/21d67.svg" alt="馬酔木明朝 2.007 の𡵧" width="42" height="42"> | <img src="glyph-records/forms/21d67-next.svg" alt="𡵧の2.008の字形" width="42" height="42"> |
| [𢥫 `U+2296B`](glyph-records/38.md#u2296b) | 未収録 | <img src="glyph-records/forms/2296b.svg" alt="馬酔木明朝 2.007 の𢥫" width="42" height="42"> | 変更なし |

[続けて読む　39](glyph-records/39.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [𢬌 `U+22B0C`](glyph-records/39.md#u22b0c) | 未収録 | <img src="glyph-records/forms/22b0c.svg" alt="馬酔木明朝 2.007 の𢬌" width="42" height="42"> | 変更なし |
| [𢬌 `U+2F8B8`](glyph-records/39.md#u2f8b8) | 未収録 | <img src="glyph-records/forms/2f8b8.svg" alt="馬酔木明朝 2.007 の𢬌" width="42" height="42"> | 変更なし |
| [𣀊 `U+2300A`](glyph-records/39.md#u2300a) | 未収録 | <img src="glyph-records/forms/2300a.svg" alt="馬酔木明朝 2.007 の𣀊" width="42" height="42"> | <img src="glyph-records/forms/2300a-next.svg" alt="𣀊の2.008の字形" width="42" height="42"> |
| [𣀊 `U+2F8CA`](glyph-records/39.md#u2f8ca) | 未収録 | <img src="glyph-records/forms/2f8ca.svg" alt="馬酔木明朝 2.007 の𣀊" width="42" height="42"> | <img src="glyph-records/forms/2300a-next.svg" alt="𣀊の2.008の字形" width="42" height="42"> |
| [𣟗 `U+237D7`](glyph-records/39.md#u237d7) | 未収録 | <img src="glyph-records/forms/237d7.svg" alt="馬酔木明朝 2.007 の𣟗" width="42" height="42"> | 変更なし |
| [𣫔 `U+23AD4`](glyph-records/39.md#u23ad4) | 未収録 | <img src="glyph-records/forms/23ad4.svg" alt="馬酔木明朝 2.007 の𣫔" width="42" height="42"> | 変更なし |
| [𣾎 `U+23F8E`](glyph-records/39.md#u23f8e) | 未収録 | <img src="glyph-records/forms/23f8e.svg" alt="馬酔木明朝 2.007 の𣾎" width="42" height="42"> | <img src="glyph-records/forms/23f8e-next.svg" alt="𣾎の2.008の字形" width="42" height="42"> |
| [𣾎 `U+2F911`](glyph-records/39.md#u2f911) | 未収録 | <img src="glyph-records/forms/2f911.svg" alt="馬酔木明朝 2.007 の𣾎" width="42" height="42"> | <img src="glyph-records/forms/23f8e-next.svg" alt="𣾎の2.008の字形" width="42" height="42"> |
| [𤆦 `U+241A6`](glyph-records/39.md#u241a6) | 未収録 | <img src="glyph-records/forms/241a6.svg" alt="馬酔木明朝 2.007 の𤆦" width="42" height="42"> | 変更なし |
| [𤎅 `U+24385`](glyph-records/39.md#u24385) | 未収録 | <img src="glyph-records/forms/24385.svg" alt="馬酔木明朝 2.007 の𤎅" width="42" height="42"> | 変更なし |
| [𤏋 `U+243CB`](glyph-records/39.md#u243cb) | 未収録 | <img src="glyph-records/forms/243cb.svg" alt="馬酔木明朝 2.007 の𤏋" width="42" height="42"> | 変更なし |
| [𤗼 `U+245FC`](glyph-records/39.md#u245fc) | 未収録 | <img src="glyph-records/forms/245fc.svg" alt="馬酔木明朝 2.007 の𤗼" width="42" height="42"> | <img src="glyph-records/forms/245fc-next.svg" alt="𤗼の2.008の字形" width="42" height="42"> |
| [𤥭 `U+2496D`](glyph-records/39.md#u2496d) | 未収録 | <img src="glyph-records/forms/2496d.svg" alt="馬酔木明朝 2.007 の𤥭" width="42" height="42"> | <img src="glyph-records/forms/2496d-next.svg" alt="𤥭の2.008の字形" width="42" height="42"> |

[続けて読む　40](glyph-records/40.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [𤦭 `U+249AD`](glyph-records/40.md#u249ad) | 未収録 | <img src="glyph-records/forms/249ad.svg" alt="馬酔木明朝 2.007 の𤦭" width="42" height="42"> | 変更なし |
| [𤾂 `U+24F82`](glyph-records/40.md#u24f82) | 未収録 | <img src="glyph-records/forms/24f82.svg" alt="馬酔木明朝 2.007 の𤾂" width="42" height="42"> | 変更なし |
| [𥚚 `U+2569A`](glyph-records/40.md#u2569a) | 未収録 | <img src="glyph-records/forms/2569a.svg" alt="馬酔木明朝 2.007 の𥚚" width="42" height="42"> | 変更なし |
| [𥚚 `U+2F954`](glyph-records/40.md#u2f954) | 未収録 | <img src="glyph-records/forms/2f954.svg" alt="馬酔木明朝 2.007 の𥚚" width="42" height="42"> | 変更なし |
| [𥫫 `U+25AEB`](glyph-records/40.md#u25aeb) | 未収録 | <img src="glyph-records/forms/25aeb.svg" alt="馬酔木明朝 2.007 の𥫫" width="42" height="42"> | 変更なし |
| [𥱌 `U+25C4C`](glyph-records/40.md#u25c4c) | 未収録 | <img src="glyph-records/forms/25c4c.svg" alt="馬酔木明朝 2.007 の𥱌" width="42" height="42"> | 変更なし |
| [𥳽 `U+25CFD`](glyph-records/40.md#u25cfd) | 未収録 | <img src="glyph-records/forms/25cfd.svg" alt="馬酔木明朝 2.007 の𥳽" width="42" height="42"> | 変更なし |
| [𦔣 `U+26523`](glyph-records/40.md#u26523) | 未収録 | <img src="glyph-records/forms/26523.svg" alt="馬酔木明朝 2.007 の𦔣" width="42" height="42"> | 変更なし |
| [𦔣 `U+2F97C`](glyph-records/40.md#u2f97c) | 未収録 | <img src="glyph-records/forms/2f97c.svg" alt="馬酔木明朝 2.007 の𦔣" width="42" height="42"> | 変更なし |
| [𦞈 `U+26788`](glyph-records/40.md#u26788) | 未収録 | <img src="glyph-records/forms/26788.svg" alt="馬酔木明朝 2.007 の𦞈" width="42" height="42"> | 変更なし |
| [𦞵 `U+267B5`](glyph-records/40.md#u267b5) | 未収録 | <img src="glyph-records/forms/267b5.svg" alt="馬酔木明朝 2.007 の𦞵" width="42" height="42"> | <img src="glyph-records/forms/267b5-next.svg" alt="𦞵の2.008の字形" width="42" height="42"> |
| [𦞵 `U+2F988`](glyph-records/40.md#u2f988) | 未収録 | <img src="glyph-records/forms/2f988.svg" alt="馬酔木明朝 2.007 の𦞵" width="42" height="42"> | <img src="glyph-records/forms/267b5-next.svg" alt="𦞵の2.008の字形" width="42" height="42"> |
| [𦩀 `U+26A40`](glyph-records/40.md#u26a40) | 未収録 | <img src="glyph-records/forms/26a40.svg" alt="馬酔木明朝 2.007 の𦩀" width="42" height="42"> | 変更なし |

[続けて読む　41](glyph-records/41.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [𦮯 `U+26BAF`](glyph-records/41.md#u26baf) | 未収録 | <img src="glyph-records/forms/26baf.svg" alt="馬酔木明朝 2.007 の𦮯" width="42" height="42"> | 変更なし |
| [𨔆 `U+28506`](glyph-records/41.md#u28506) | 未収録 | <img src="glyph-records/forms/28506.svg" alt="馬酔木明朝 2.007 の𨔆" width="42" height="42"> | 変更なし |
| [𨣉 `U+288C9`](glyph-records/41.md#u288c9) | 未収録 | <img src="glyph-records/forms/288c9.svg" alt="馬酔木明朝 2.007 の𨣉" width="42" height="42"> | 変更なし |
| [𨫃 `U+28AC3`](glyph-records/41.md#u28ac3) | 未収録 | <img src="glyph-records/forms/28ac3.svg" alt="馬酔木明朝 2.007 の𨫃" width="42" height="42"> | 変更なし |
| [𩅰 `U+29170`](glyph-records/41.md#u29170) | 未収録 | <img src="glyph-records/forms/29170.svg" alt="馬酔木明朝 2.007 の𩅰" width="42" height="42"> | 変更なし |
| [𩍈 `U+29348`](glyph-records/41.md#u29348) | 未収録 | <img src="glyph-records/forms/29348.svg" alt="馬酔木明朝 2.007 の𩍈" width="42" height="42"> | <img src="glyph-records/forms/29348-next.svg" alt="𩍈の2.008の字形" width="42" height="42"> |
| [𩵝 `U+29D5D`](glyph-records/41.md#u29d5d) | 未収録 | <img src="glyph-records/forms/29d5d.svg" alt="馬酔木明朝 2.007 の𩵝" width="42" height="42"> | 変更なし |
| [𩼳 `U+29F33`](glyph-records/41.md#u29f33) | 未収録 | <img src="glyph-records/forms/29f33.svg" alt="馬酔木明朝 2.007 の𩼳" width="42" height="42"> | 変更なし |
| [𪂬 `U+2A0AC`](glyph-records/41.md#u2a0ac) | 未収録 | <img src="glyph-records/forms/2a0ac.svg" alt="馬酔木明朝 2.007 の𪂬" width="42" height="42"> | <img src="glyph-records/forms/2a0ac-next.svg" alt="𪂬の2.008の字形" width="42" height="42"> |
| [𪈎 `U+2A20E`](glyph-records/41.md#u2a20e) | 未収録 | <img src="glyph-records/forms/2a20e.svg" alt="馬酔木明朝 2.007 の𪈎" width="42" height="42"> | 変更なし |
| [𪈎 `U+2FA13`](glyph-records/41.md#u2fa13) | 未収録 | <img src="glyph-records/forms/2fa13.svg" alt="馬酔木明朝 2.007 の𪈎" width="42" height="42"> | 変更なし |

[続けて読む　42](glyph-records/42.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [𪤕 `U+2A915`](glyph-records/42.md#u2a915) | 未収録 | <img src="glyph-records/forms/2a915.svg" alt="馬酔木明朝 2.007 の𪤕" width="42" height="42"> | 変更なし |
| [𪥶 `U+2A976`](glyph-records/42.md#u2a976) | 未収録 | <img src="glyph-records/forms/2a976.svg" alt="馬酔木明朝 2.007 の𪥶" width="42" height="42"> | 変更なし |
| [𪶦 `U+2ADA6`](glyph-records/42.md#u2ada6) | 未収録 | <img src="glyph-records/forms/2ada6.svg" alt="馬酔木明朝 2.007 の𪶦" width="42" height="42"> | 変更なし |
| [𪸑 `U+2AE11`](glyph-records/42.md#u2ae11) | 未収録 | <img src="glyph-records/forms/2ae11.svg" alt="馬酔木明朝 2.007 の𪸑" width="42" height="42"> | 変更なし |
| [𪸵 `U+2AE35`](glyph-records/42.md#u2ae35) | 未収録 | <img src="glyph-records/forms/2ae35.svg" alt="馬酔木明朝 2.007 の𪸵" width="42" height="42"> | 変更なし |
| [𪽶 `U+2AF76`](glyph-records/42.md#u2af76) | 未収録 | <img src="glyph-records/forms/2af76.svg" alt="馬酔木明朝 2.007 の𪽶" width="42" height="42"> | 変更なし |
| [𫁹 `U+2B079`](glyph-records/42.md#u2b079) | 未収録 | <img src="glyph-records/forms/2b079.svg" alt="馬酔木明朝 2.007 の𫁹" width="42" height="42"> | 変更なし |
| [𫂙 `U+2B099`](glyph-records/42.md#u2b099) | 未収録 | <img src="glyph-records/forms/2b099.svg" alt="馬酔木明朝 2.007 の𫂙" width="42" height="42"> | <img src="glyph-records/forms/2b099-next.svg" alt="𫂙の2.008の字形" width="42" height="42"> |
| [𫃠 `U+2B0E0`](glyph-records/42.md#u2b0e0) | 未収録 | <img src="glyph-records/forms/2b0e0.svg" alt="馬酔木明朝 2.007 の𫃠" width="42" height="42"> | 変更なし |
| [𫑿 `U+2B47F`](glyph-records/42.md#u2b47f) | 未収録 | <img src="glyph-records/forms/2b47f.svg" alt="馬酔木明朝 2.007 の𫑿" width="42" height="42"> | 変更なし |

[続けて読む　43](glyph-records/43.md)

| 対象字<br>符号位置 | 一点明朝正字<br>v1.1 | 馬酔木明朝<br>2.007 | 馬酔木明朝<br>2.008 |
| --- | :---: | :---: | :---: |
| [𫞻 `U+2B7BB`](glyph-records/43.md#u2b7bb) | 未収録 | <img src="glyph-records/forms/2b7bb.svg" alt="馬酔木明朝 2.007 の𫞻" width="42" height="42"> | 変更なし |
| [𫥇 `U+2B947`](glyph-records/43.md#u2b947) | 未収録 | <img src="glyph-records/forms/2b947.svg" alt="馬酔木明朝 2.007 の𫥇" width="42" height="42"> | 変更なし |
| [𭧴 `U+2D9F4`](glyph-records/43.md#u2d9f4) | 未収録 | <img src="glyph-records/forms/2d9f4.svg" alt="馬酔木明朝 2.007 の𭧴" width="42" height="42"> | <img src="glyph-records/forms/2d9f4-next.svg" alt="𭧴の2.008の字形" width="42" height="42"> |
