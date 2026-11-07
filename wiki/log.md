# Log

> 直近 7 日分のみ。全件 compact 履歴は [log.txt](log.txt)、それより古い entry の詳細は `git log -- wiki/log.md` で参照。
> 更新は `python3 scripts/refresh_logs.py` で log.txt と log.md を再生成する。

## [2026-11-07 20:30] file back | ページをまたいだ食い違いの監査（Codex gpt-6.1-sol、閉じる 7・現状更新 11・継続 41・人の判断待ち 8、本物 8・古い方が残っている 4・判定できない 4）

- grasp-nishio のセッションから、Codex にページ間の矛盾（数値・日付・決定・名前・状態）を探させ一次ソースでどちらが現状かを確かめさせ、別の Codex セッションが全件を敵対的に検証した。報告は raw/consistency-audit-2026-11-07.md・raw/consistency-verify-2026-11-07.md

## [2026-11-07 20:30] file back | Open Questions の現状突合（Codex gpt-6.1-sol、閉じる 7・現状更新 11・継続 41・人の判断待ち 8）

- grasp-nishio のセッションから、Codex に `## Open Questions` の各項目を一次ソース（git blame・Updates・log・参照先の repo）で突合させ、別の Codex セッションが全判定を敵対的に検証した。報告は raw/open-questions-triage-2026-11-07.md・raw/open-questions-verify-2026-11-07.md

## [2026-10-08 12:10] filing-back | 安野事例の所在（前文ではなく本文 5-4）を [[japan-reverse-import]] で訂正


安野の 2024 年都知事選 Talk to the City 事例を `日本語版刊行に寄せて` に置いていた記述を、本文 5-4 拡張熟議 末尾（英語 upstream PR #1043 由来）に訂正。ワイルの前文②が出馬と 15 万票に触れる点は残した。2026-10-07 の wiki森横断の事実確認で見つかったもの。

## [2026-10-06 22:27] filing-back | Words as Public Goods 動画の英語版設計（対称な締め・少数言語への拡張）を [[words-as-public-goods-lt]] に追記



英語版の締め案 "Listen for the words your language is missing" を西尾が「上から目線」と評したことから、語の輸出は自言語の穴も認める対称性の上でしか招待として届かない、という含意を記録。英語版の設計方針（§6 と「開門造車」で締める、hole→gap、ロシア語の青を Glen の詩の中国語訳体験に差し替え、English Replay ページを根拠に少数言語一般へ拡張）と未決事項（詩のどの行を見せるか、日本語版の締め）を Updates に追加。
