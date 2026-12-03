---
type: analysis
summary: 安野貴博の 2024 年東京都知事選キャンペーンで使われたブロードリスニング (Talk to the City) が、本書日本語版の本文に逆輸入された。原書執筆後に発生した日本コミュニティの実践が、翻訳プロセスで本書を extend した例。
sources:
  - correspondences.yaml
  - https://github.com/nishio/plurality-llm-wiki-ja/blob/main/wiki/concepts/ブロードリスニング.md
---

# 日本コミュニティから本書への逆輸入

## 観察

`correspondences.yaml` の `ja-only` セクションには、本書英語版執筆時点では存在しなかった日本側の実践に対応する 2 つの concept page が登録されている:

| JA concept | 由来 |
|---|---|
| `ブロードリスニング` | 安野貴博の 2024 年東京都知事選で使われた手法。Plurality 本日本語版で事例として組み込まれた |
| `デジタル民主主義 2030` | 2025 年に安野貴博と鈴木健が立ち上げた日本独自プロジェクト |

両 concept は **本書英語版が刊行された後に生まれた日本側の実践** であり、日本語版刊行のタイミングでテキストに織り込まれた。

## なぜこの観察が成立しているか

安野貴博の 2024 年東京都知事選の事例（`Talk to the City` で視点を可視化し、15 万票超を獲得）は、Plurality 本日本語版の本文 `5-4 拡張熟議` の末尾に記述されている（脚注 415-418 つき）。`日本語版刊行に寄せて` では Glen Weyl の前文②が 2024 年 7 月の来日に絡めて安野の出馬と 15 万票に触れるが、`Talk to the City` を使った手法の記述は本文 5-4 の側にある。5-4 のこの段落は 2024 年の英語版 PDF にはなく、upstream の pluralitybook/plurality に PR #1043（nishio、2024-12-21）で追加されたもの。日本コミュニティの実践 → 本書の追加レイヤー、という逆向きの contribution パスが存在している。

`デジタル民主主義 2030` は 2025 年に立ち上がったプロジェクトで、Plurality 本日本語版で言及される。本書日本語版が出版される時点で既に「事後的な日本側の追加情報」を含んだ書籍として刊行されている。

## なぜ価値ある観察か

通常の翻訳書は「原書を別言語に移す」一方向の operation だが、Plurality 本日本語版は **原書を別言語に移しつつ、翻訳プロセス中に発生した実装事例を追加情報として組み込む** という双方向 operation を行っている。CC0 license と open-source 執筆プロセスがこの双方向性を可能にしている。

結果として、JA 概念空間には「本書執筆時点の英語版」「2024 年中に追加された日本側事例」「2025 年の追加プロジェクト言及」という時間的に異なる layer が混在している。これは固定された原書 → 翻訳 という単純なモデルでは捉えられない。

## EN 側への影響可能性

逆方向の question: もし EN 側で次の改訂版が出るなら、JA 側で発生したブロードリスニング / デジタル民主主義 2030 は EN 本文に逆翻訳されて取り込まれるか?

これは Plurality という open object が **言語間で reciprocal に拡張される** 構造を持っているかを試す observable な仮説になる。

## Open Questions

- 他の言語版 (zh, de, el, th) でも同種の reverse-import が起こっているか
- 「原書」と「翻訳」の区別が崩れる構造は Plurality 概念体系自体 (協働ベースの knowledge production) を体現している ── これは reflexive な意味でも価値がある観察か
- 安野の Talk to the City / AI あんの事例は、英語 upstream 本文 5-4 にも日本語版本文 5-4 にもある。旧英語 PDF・英語 upstream・日本語版・JA wiki の版を特定したうえで、説明や数値の細部にどの差があるか。

## Updates

- 2026-10-08: 「なぜこの観察が成立しているか」の段落を訂正。旧記述は安野の Talk to the City 事例を `日本語版刊行に寄せて` に置いていたが、事例の本体は本文 5-4 拡張熟議の末尾にある（日本語版テキストで確認）。前文で触れるのはワイルの前文②の出馬と 15 万票まで。また 5-4 の段落は英語 upstream に PR #1043 で入っており（[pluralitybook-upstream-2024-2026](https://github.com/nishio/plurality-llm-wiki-en/blob/main/wiki/sources/pluralitybook-upstream-2024-2026.md)、en 子 wiki。2026-12-04 lint: 親 wiki 内では解決しない wikilink だったので、他の頁と同じく子 wiki の GitHub URL にした）、「EN 側への影響可能性」の問いは、実際には英語 upstream が先に取り込み、日本語版がそれを訳した、という順序だった。

- 2026-11-07: Open Questions の元項目を現状更新した。安野事例は日本語版だけでなく英語 upstream 本文にもあることが既に確かめられている。旧 PDF、英語 upstream、日本語版、JA wiki のどの版を比べるかを特定した問いにする。細部の網羅的な差分比較は未実施。（根拠: 親 c78591f（2026-10-08）、wiki/analyses/japan-reverse-import.md:48。/Users/nishio/plurality-llm-wiki/wikis/plurality-llm-wiki-en/wiki/concepts/Augmented-Deliberation.md:74・78（4470272、2026-05-27）。/Users/nishio/plurality/contents/english/5-4-augmented-deliberation.md:92、/Users/nishio/plurality-llm-wiki/wikis/plurality-llm-wiki-ja/wiki/concepts/ブロードリスニング.md:25。）旧項目: JA wiki の `ブロードリスニング` page と、Plurality 本での `Talk to the City` の扱いに版差はあるか
