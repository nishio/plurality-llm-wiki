---
type: analysis
summary: JA wiki は鈴木健由来の concept page を 4 つ持ち、EN 側に対応する dedicated 概念がない。JA 概念空間が独自に持つ理論系譜。
sources:
  - correspondences.yaml
  - https://github.com/nishio/plurality-llm-wiki-ja/blob/main/wiki/sources/plurality-book.md
---

# 鈴木健 lineage は JA 側固有の理論系譜である

## 観察

`correspondences.yaml` の `ja-only (en: ~)` セクションには、鈴木健に由来する 4 つの concept page が並んでいる:

| JA concept | 性質 |
|---|---|
| `なめらかな社会とその敵` | 鈴木健 (2013) の著書そのもの。Plurality 本日本語版で「双子の書籍」と位置付けられた |
| `分人` | ジル・ドゥルーズ → 鈴木健経由で本書日本語版 5-6 多元投票の脚注に取り込まれた概念 |
| `分人民主主義` | 分人を基礎にした民主主義思想 |
| `PICSY` | 鈴木健の貨幣システム |

EN 側にはこれら 4 つに対応する dedicated concept page が存在しない。

## なぜこの観察が成立しているか

Plurality 本英語版は鈴木健の業績を本文中で深く扱わない。しかし日本語版では、鈴木健自身が `日本語版解説` を執筆し、自著 `なめらかな社会とその敵` を Plurality の「双子の書籍」と位置づけ、`分人` 概念を 5-6 多元投票の理論的祖先として明示している。

つまり JA 側の Plurality 概念空間は、本書日本語版という contact surface を介して鈴木健の理論系譜と接続されている。この接続は英語版の本体 (Glen Weyl / Audrey Tang による執筆部分) には存在せず、日本語版の追加レイヤー (解説 + 訳注 + 寄稿) によって生まれている。

## なぜ価値ある観察か

EN だけを navigate する読者は、本書日本語版で Plurality に組み込まれた「鈴木健 lineage」をまったく知ることができない。逆に JA を navigate する読者は、Plurality の理論的源流に **2013 年の日本側の独立した発想 (なめらかな社会)** があるという理解を自然に獲得する。

これは Plurality 概念体系の「同じ本の翻訳」ではなく、**JA 側で本書が拡張されている** ことを示す。Plurality は英語版で完結する固定された対象ではなく、各言語コミュニティで extend される open object である。

## Open Questions

- 他の言語版 (zh, ko, etc.) も同様に「現地の lineage」を持ち込む可能性が高い。多元宇宙の概念体系は言語ごとに *increment* されていく構造になっているか
- 「Plurality は鈴木健的なめらかさを含むのか」は引き続き未決。EN の Nameraka-Society にも、Plurality の前駆・代案・補完のどれとして読むかという問いがあり、JA だけに閉じた論点ではなくなった。

## Updates

- 2026-11-07: 分人の系譜の人物名を平野啓一郎からジル・ドゥルーズへ訂正した。本書脚注はドゥルーズの概念を鈴木健が政治的に拡張したと記す。平野の用法とこの系譜を混同しない。（根拠: 親 82db33d、[[plural-voting-lineages]]:17、JA db3ff68 の wiki/concepts/分人.md:12、/Users/nishio/plurality-llm-wiki/wikis/plurality-llm-wiki-ja/raw/PLURALITY_Japanese.txt:9836-9841。）

- 2026-11-07: Open Questions の元項目を閉じた。EN に鈴木健の系譜は実際に入り、更新されたページが特定できる。Plural-Voting/Liquid-Democracy、Social-Markets、The-Lost-Dao が更新され、Nameraka-Society と Ken-Suzuki が新設された。Plurality 定義ページそのものを鈴木の射程に合わせて変更したという証拠はない。（根拠: EN 4470272（2026-05-27）の差分と追加ファイル一覧。/Users/nishio/plurality-llm-wiki/wikis/plurality-llm-wiki-en/wiki/concepts/Plural-Voting.md:53、Social-Markets.md:53、Nameraka-Society.md:41、/Users/nishio/plurality-llm-wiki/wikis/plurality-llm-wiki-en/wiki/entities/Ken-Suzuki.md:11。/Users/nishio/plurality/contents/english/3-3-the-lost-dao.md:153・163・171（追加を辿る git log -S は086b835、2024-12-24）。）旧項目: もし鈴木健 lineage が EN 側に逆輸入されたら、どの EN concept page が更新されるか? `Plural-Voting` の系譜記述、`Social-Markets` の貨幣設計、`Plurality` 概念定義のいずれもが影響を受けうる
- 2026-11-07: Open Questions の元項目を現状更新した。EN にも、なめらかな社会が Plurality の前駆・代案・補完のどれかという未決の問いができている。JA だけの問いと読む前提を改める。包含の答え自体は未決。（根拠: EN 4470272（2026-05-27）、/Users/nishio/plurality-llm-wiki/wikis/plurality-llm-wiki-en/wiki/concepts/Nameraka-Society.md:67・71。）旧項目: 「Plurality は鈴木健的なめらかさを含むのか」という問いは、JA 側の運用上 ja-distinctive な question であり EN 側からは生じにくい
