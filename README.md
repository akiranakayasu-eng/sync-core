# sync-core

[日本語](#日本語) | [English](#english)

## 日本語

SyncPlayer（展示向け）と、今後のリアルタイム演出向けアプリが共有する Rust の核です。入出力を持たない計算（同期・メッセージ・追従・キューの進行・配置の木など）と、その共通の試験データを置きます。

- `cross/proto` — 同期の約束（protocol 1/2）、時計合わせ、メッセージ、追従するマスターの選び方
- `cross/cue-core` — キューの進行（再生リスト・切り替え・goto・panic）。映像・音・通信・UI は持たない
- `docs/core` — 核の仕様、差の一覧、載せ替えの順序、切り出し計画
- `docs/design/*-vectors.json` と `tools/gen-*` — 共通の試験データと、規則から作る生成スクリプト
- `tools/check-core-boundary.py` — 核にアプリ名・アプリ専用の枠組みが入っていないかの検査（CI）

規則: アプリ固有の違いは呼び出し側（プラグイン）で足す。核にアプリ名・アプリ固有の処理を入れない。核の改良は核のリポジトリ自体を直し、版を上げる。アプリは版固定で取り込む。ライセンスは MIT。

状態: SyncPlayer の `cross/` から履歴ごと切り出した直後（2026-12-16）。SyncPlayer 側の取り込みは別の PR で行う。

## English

The Rust core shared by SyncPlayer (exhibition) and the upcoming real-time performance app. It holds I/O-free calculations (sync, messages, follower selection, cue playout, layout tree …) and their shared test vectors.

- `cross/proto` — sync protocol (v1/2), clock sync, messages, follower master selection
- `cross/cue-core` — cue playout (playlist, transitions, goto, panic); no video, audio, network or UI
- `docs/core` — core spec, gap list, migration order, extraction plan
- `docs/design/*-vectors.json` and `tools/gen-*` — shared test vectors and the generators that derive them from the written rules
- `tools/check-core-boundary.py` — CI check that no app names or app-only frameworks enter the core

Rules: app differences are added by the caller (plugins). No app names or app-specific logic in the core. Improve the core in this repository and bump the version; apps pin a version. License: MIT.

Status: just extracted with history from SyncPlayer's `cross/` (2026-12-16). SyncPlayer adopts it in a separate PR.
