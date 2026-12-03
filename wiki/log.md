# Log

> 直近 7 日分のみ。全件 compact 履歴は [log.txt](log.txt)、それより古い entry の詳細は `git log -- wiki/log.md` で参照。
> 更新は `python3 scripts/refresh_logs.py` で log.txt と log.md を再生成する。

## [2026-12-04 03:09] filing-back | lint で子 wiki への壊れた wikilink 1 件を直し、log の見出しの型を揃えた


- 機械 lint: [[japan-reverse-import]] の Updates が en 子 wiki の source 頁を `[[...]]` で張っていて、親 wiki 内では解決しなかった。他の頁と同じく子 wiki の GitHub URL のリンクにした
- log: 2026-11-07 の 2 entry の型が `file back`（空白入り）で、`refresh_logs.py` の見出しの正規表現（`[a-z-]+`）に合わず、refresh のたびに log.txt に入らないまま log.md から消える状態だった。この wiki の型 `filing-back` に揃えた
- 孤立 2（meta-wishlist・wiki-forest）はどちらも index に載っているので残した。11-07 の Codex の突合以降に頁の変更は無く、新しい食い違いは見つからなかった
