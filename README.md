# wasm-runtime

Release type: `library`

WebAssembly binary parser written in Rust — decodes every known section of the WebAssembly MVP binary format into typed structs.

Rust 製 WebAssembly バイナリパーサー。WebAssembly MVP バイナリフォーマットの全既知セクションを型付き構造体にデコードします。

## Status / 現状

- Updated: 2026-12-26
- Stage: Parsing of all known WebAssembly sections (0-12), validation and the wasm-dump CLI are implemented. Not published on crates.io. The last code change was on 2026-11-08; only docs and CI changed since.
- Next: Fix #227 (validation misses invalid references in init expressions). Before publishing, do #236 (rename the crate, since the name is taken).

- 更新日: 2026-12-26
- 段階: WebAssembly の全既知セクション(0〜12)の解析、検証、wasm-dump コマンドは実装済み。crates.io へは未公開。中身の変更は 2026-11-08 が最後で、その後は文書と CI だけ。
- 次にやること: #227(初期化式の不正な参照を検証が見逃す)を直す。公開するなら、先に #236(名前が使われているので crate 名を変える)。

## Features / 機能

- Validates the 8-byte wasm module header (magic + version) / 8 バイトの wasm モジュールヘッダー検証
- Iterates over all section headers via a lazy iterator / 遅延イテレーターによる全セクションヘッダーの走査
- Decodes **all known sections (ids 0–12)** into typed structs: Custom, Type, Import, Function, Table, Memory, Global, Export, Start, Element, Code, Data, DataCount / **全既知セクション（id 0–12）**を型付き構造体にデコード
- LEB128 (unsigned/signed) decoder with overflow and boundary checks / オーバーフロー・境界チェック付き LEB128 デコーダー
- Cross-section validation (`validate()`) / セクション横断バリデーション
- `wasm-dump` CLI: compact section list, verbose decoded output, validation / `wasm-dump` CLI
- `--stats`: module summary statistics / モジュールのサマリー統計
- `--wat`: WAT (WebAssembly Text format) output / WAT（WebAssembly テキスト形式）出力
- `--timing`: parse time measurement / パース時間の計測
- `--explain`: byte-level annotated explanation of the module / モジュールのバイト単位の注釈付き解説
- `--diff`: section-size diff between two wasm modules (contents are not compared) / 2つの wasm モジュール間のセクションサイズの差分（内容は比較しない）

## Directory structure / ディレクトリ構成

```
src/
  lib.rs          — crate root
  prelude.rs      — common re-exports
  parser.rs       — header parser, LEB128 decoders, section_iter, ParseError
  module.rs       — Module struct, parse_module(), validate(), ValidationError
  sections/       — decoders and Display impls for each known section
    mod.rs        — section dispatch, apply_section()
    custom.rs, data.rs, element.rs, export.rs, func.rs,
    global.rs, import.rs, misc.rs, types.rs
  diff.rs         — module diffing
  explain.rs      — annotated/explained decoding output
  stats.rs        — section/size statistics
  wat.rs          — WAT (WebAssembly Text) rendering
  bin/
    wasm-dump.rs  — CLI entry point
tests/
  cli.rs, integration.rs, error_handling.rs, error_context.rs,
  section_events.rs, snapshot_tests.rs, proptest_suite.rs
  section_order.rs       — section order / duplicate checks
  section_size.rs        — rejects sections whose declared size exceeds the decoded content
  spec_conformance.rs    — official WebAssembly testsuite conformance (needs SPEC_TESTSUITE_DIR and wasm-tools; skipped otherwise)
  spec_expected_failures.txt — pinned set of known spec failures
  proptest_suite.proptest-regressions — saved proptest regression seeds
  fixtures/              — sample .wasm inputs
  snapshots/             — insta snapshots for snapshot_tests.rs
```

## Design decisions / 設計判断（ADR）

- [Design error types first](docs/adr/ADR-001-design-error-types-first.md) — エラー型を先に設計
- [Property-test LEB128](docs/adr/ADR-002-property-test-leb128.md) — LEB128 をプロパティテストで検証
- [Unify const expressions](docs/adr/ADR-003-unify-const-expr.md) — 定数式を `ConstExpr` に統一

## Requirements / 必要環境

- Rust ≥ 1.65.0 (edition 2021)

## Build / ビルド

```bash
cargo build --release
```

## Usage / 使い方

```bash
wasm-dump path/to/file.wasm            # compact section list / セクション一覧
wasm-dump --verbose path/to/file.wasm  # decoded contents / デコード出力
wasm-dump --validate path/to/file.wasm # cross-section validation / バリデーション
wasm-dump --stats path/to/file.wasm    # summary statistics / サマリー統計
wasm-dump --wat path/to/file.wasm      # WAT text output / WAT テキスト出力
wasm-dump --timing path/to/file.wasm   # parse time measurement / パース時間計測
wasm-dump --explain path/to/file.wasm  # byte-level annotated explanation / バイト単位の注釈付き解説
wasm-dump --explain --explain-max-lines 500000 path/to/file.wasm # explain line cap (default 100000, 0 = unlimited; may use a lot of memory on large inputs) / --explain の行数上限(既定 100000、0 で無制限。大きな入力ではメモリを大量に消費)
wasm-dump --max-size 1048576 path/to/file.wasm # input size limit in bytes (default 268435456 = 256 MiB) / 入力サイズ上限(バイト)
wasm-dump --diff [--max-size <bytes>] a.wasm b.wasm # section-size diff between two modules / 2モジュール間のセクションサイズ差分
```

### Example output / 出力例

```
magic: 0x6D736100, version: 1
sections:
  [ 1] type     size=7  (1 types)
  [ 3] func     size=2  (1 funcs)
  [ 7] export   size=7  (1 exports)
  [10] code     size=9  (1 funcs)
```

## Test / テスト

```bash
cargo test
```

Tests covering header parsing, LEB128 decoding, section iteration, all section decoders, cross-section validation, and error handling.

ヘッダーパース・LEB128 デコード・全セクションデコーダー・セクション横断バリデーション・エラーハンドリングを網羅するテスト。

## Conformance / 仕様適合性

Measured against the official [WebAssembly testsuite](https://github.com/WebAssembly/testsuite) (commit `44f1503`, 11 files: binary, custom, data, elem, func, global, imports, memory, start, table, type). Needs `wasm-tools`; skipped otherwise.
公式 testsuite（コミット `44f1503`、11 ファイル）で測定。`wasm-tools` が必要で、無ければ skip。

```bash
git clone --depth 1 https://github.com/WebAssembly/testsuite.git /tmp/testsuite
SPEC_TESTSUITE_DIR=/tmp/testsuite cargo test --test spec_conformance -- --nocapture
```

| | Result / 結果 | Note / 備考 |
| --- | --- | --- |
| Valid modules accepted / 正しいモジュールの受理 | 210 / 247 | All 37 failures use post-MVP features (reference types, extended const, tags); `wasm-tools validate -f mvp` rejects all 37 too / 失敗 37 件は全て MVP 後の拡張で、`wasm-tools validate -f mvp` でも 37 件とも無効 |
| Malformed binaries rejected / 壊れたバイナリの拒否 | 115 / 120 | The remaining 5 are unknown section ids, accepted on purpose (shown as `unknown` by the dump tool). Function bodies are scanned as instruction streams (immediate lengths and block structure only, no execution or type checks) / 残り 5 件は不明なセクション ID で、dump ツールが表示するため意図的に受理。関数本体は命令列として走査する（即値の長さとブロック構造のみ。実行も型検査もしない） |

The failure set is pinned in `tests/spec_expected_failures.txt`; the test fails when it changes (regression or an unrecorded improvement).
失敗の集合は `tests/spec_expected_failures.txt` に固定し、変わるとテストが落ちる。

## CI pin update / CI の reusable workflow の固定SHAを更新する

`qa-workflows` has no tags, so dependabot cannot bump it; the SHA pins in `.github/workflows/ci.yml` are updated by hand.

`qa-workflows` はタグが無く dependabot が更新できないため、`.github/workflows/ci.yml` の SHA 固定は手動で更新する。

1. 現在の固定SHA: `grep -n 'qa-workflows' .github/workflows/ci.yml`
2. 固定SHAが upstream main 上にあるか・遅れ: `gh api repos/flipslidersand-labs/qa-workflows/compare/<固定SHA>...main --jq '[.status,.ahead_by]'`
   - `.status` が `identical`(最新)か `ahead`(main が先行、固定SHAは main の祖先)なら main 上。`diverged` / `behind` なら main 上にない。固定SHAが存在せず 404 になる場合も main 上にない扱い。
   - `.ahead_by` は `ahead` のときだけ意味を持ち(main が固定SHAより何コミット先行か=遅れ。0 なら最新)、`diverged` では遅れの数として使えない。
3. 更新する場合は main の HEAD SHA(`gh api repos/flipslidersand-labs/qa-workflows/commits/main --jq .sha`)を取り、ci.yml の2か所(`rust-test.yml` と `reviewdog-rust.yml`)を同じ値に揃え、行末コメントの日付も直して PR を出す。

## License

MIT
