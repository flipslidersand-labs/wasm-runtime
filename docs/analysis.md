# 分析: wasm-runtime

- 更新日: 2026-12-27
- 対象: `2cd63a6`
- 結論: 良い点は、テストと仕様適合の基準を持つこと。弱点は、その適合テストが CI では中身を実行せずに通ること。

このファイルは、改修の前に読む指針と問題点の一覧です。数字の推移は [metrics.csv](metrics.csv)、リポの概要は [README](../README.md) にあります。手元ではコードもテストも動かしていません。書いてあるのは、リポの中身と GitHub の記録から言えることだけです。

## 指針

- `src/parser.rs`・`src/sections/`・`src/module.rs` を変えるときは、`tests/spec_conformance.rs` を公式 testsuite つきで手元で実行する(手順は README の「Conformance」)。CI の成功だけで適合が保たれたと判断しない(R1)。失敗の集合が変わったら、理由を確かめてから `tests/spec_expected_failures.txt` を更新する。
- 依存を足す・上げるときは、`Cargo.lock` と `Cargo.msrv.lock` の両方を合わせる。MSRV は 1.65.0 で、更新の手順は `.github/workflows/ci.yml` の `msrv` ジョブのコメントにある。
- `AGENTS.md` は見出しだけで、作業の決まりは書かれていない。`CONTRIBUTING.md` に従い、1 つの PR は 1 つの変更にして、新しい動きにはテストを付ける。

## 観点別の評価

| 観点 | 評価 | 根拠 |
|---|---|---|
| 検証 | 注意 | `tests/` に CLI・エラー・スナップショット・プロパティのテストがあり、`ci.yml` はカバレッジの下限を 80 にしている。一方、公式 testsuite の適合テストは、環境変数が無いと何も調べずに成功する(R1) |
| 正確さ | 注意 | `tests/spec_expected_failures.txt` は 42 行で、README の失敗数(37 件と 5 件)と合う。一方、`validate()` は定数式の `global.get` の参照先を範囲と型しか調べない(R2) |
| 進み方 | 注意 | コミットは 135 件で、最後は 2026-12-03。2026-11-15 以降の 5 件は CI と文書の変更。git のタグは 0 件。open の Issue は 9 件、open の PR は 2 本 |

残すか、まとめるか、archive するかの判断材料(ここでは決めない)。

- 残す材料: README はリリース種別を `library` としている。テストと ADR 3 本があり、残りの課題は Issue に書かれている。
- まとめる材料: まとめ先の候補は、このリポの中身からは分からない(未確認)。
- archive の材料: タグが無く、crates.io に出すには名前の変更が要る(#236)。利用者がいるかは未確認。
- 決めるのに要る事実: ライブラリとして公開するつもりがあるか。使っている側があるか。

## 改善点

### R1 公式 testsuite の適合テストを CI で実際に動かす

- 優先: 高
- 観点: 検証
- 状態: 未着手
- 根拠: `tests/spec_conformance.rs` は、`SPEC_TESTSUITE_DIR` が無いか `wasm-tools` が無いと、そのまま return する。`.github/workflows/ci.yml` はどちらも用意していない。2026-12-03 の main の CI ログでは、このテストは `ok` で、所要は 0.00s だった
- 直し方: `ci.yml` にジョブを 1 つ足す。公式 testsuite を README と同じコミット(`44f1503`)で取り、版を固定した `wasm-tools` を入れ、`SPEC_TESTSUITE_DIR` を設定して `cargo test --test spec_conformance -- --nocapture` を実行する。そのジョブで skip したら失敗になるように、テスト側に Rust で条件を足す
- 完了条件: CI のログに `valid accepted 210/247 / malformed rejected 115/120` が出る。`wasm-tools` を外すとそのジョブが失敗する
- Issue: なし

### R2 `validate()` で定数式の `global.get` の参照先を検査する

- 優先: 中
- 観点: 正確さ
- 状態: 未着手
- 根拠: `src/module.rs` の手順 8 のコメントは、import 限定などの厳しい規則は調べないと書いている。テスト `global_init_self_reference_uses_own_type` は、自己参照が `Ok` になることを固定している
- 直し方: #227 のとおり、mutable な global の参照、自己参照と前方参照の順で、テストを先に書いて Rust で検査を足す。拡張 const をどこまで認めるかは、先に決める。`CHANGELOG.md` も直す
- 完了条件: #227 の 3 つの場合がそれぞれ `Err` になるテストがある。R1 のジョブで失敗の集合が悪化しない
- Issue: #227

### R3 初回の公開の前に crate 名を決める

- 優先: 低
- 観点: 進み方
- 状態: 未着手
- 根拠: `Cargo.toml` の名前は `wasm-runtime`。#236 の本文は、この名前が crates.io で別のプロジェクトに使われていると書いている(crates.io は見ていないので未確認)。公開しないと決めた場合は要らない
- 直し方: 公開するかを持ち主が決める。公開するなら `Cargo.toml` の `[package] name`、ロックの 2 ファイル、README、crate 名を使う `src/`・`tests/` の参照を直す
- 完了条件: `cargo publish --dry-run` が通る。新しい名前が crates.io で空いていることを確かめた記録が #236 にある
- Issue: #236
