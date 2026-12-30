# Karukan CHANGELOG

対象：Karukan カスタム版 v1〜v16（改訂版）  
更新日：2026年12月20日  
基準ソース：`karukan-main.zip`（未修正のオリジナルソース）  
最新統合パッチ：`karukan-merged-v16-default-ff00.patch`  
現行バージョン表記：`Karukan-0.1.0 ynpatch-v16`（既定値変更後も同じ）

この履歴は上流の公式リリース番号とは異なる、カスタム版の開発管理番号に基づく。
採用された変更のみを掲載し、管理番号は維持する。
後のバージョンで名称・配置先が変更された項目は、各バージョンの経緯を示し、現行仕様は「v16時点の機能・仕様」にまとめる。

## バージョン別変更履歴

### v16（改訂版）— カスタム版番号の埋め込みと表示形式の統一

#### 追加・変更
- macOSとLinuxで共通のカスタム版番号をプログラムに埋め込む。
- `karukan-engine/CUSTOM_VERSION` に整数の版番号を記録し、すべてのビルドで参照する。今後のカスタム版更新時にはこのファイルを変更し、差分・統合パッチの両方に含める。
- 上流のCargoバージョン（`0.1.0`）は維持し、表示に `ynpatch-v16` を付加する。次回以降も同じ形式で連番を使用する。
- 「ばーじょん」と入力して変換すると、現行ビルドを識別できる `Karukan-0.1.0 ynpatch-v16` が候補に出る。バージョン候補は学習対象外のままとする。
- エンジンの起動ログ、CLIの `--version`、macOSのJSON-RPC初期化結果にも新しい版表示を反映する。Gitコミットは診断用の起動ログに分離し、変換候補のバージョン表示には含めない。Gitチェックアウト・ソースアーカイブともに同じ表示形式。
- 環境変数 `KARUKAN_VERSION` でパッケージ作成者がベースバージョンを指定しても、カスタム版番号を付加する。既存の末尾の `ynpatch-vNN` は新しい番号に置き換える。
- macOSの `CFBundleShortVersionString` は上流バージョンのままとし、`CFBundleVersion` に `16`、`KarukanCustomVersion` に `ynpatch-v16` を記録する。
- macOSのカスタムpkgはレシートバージョンを `1.16` として生成する。pkg名と識別子、辞書配置先は従来どおり。
- Linuxのfcitx5アドオン設定の `Version` に `0.1.0.16` を記録する。互換性のため数値表記を維持する。
- バージョン確認に関する回帰テストを追加し、README等を更新。
- 開発途中にv17とした表示形式の修正は、正式なv16改訂版に統合した。v17を独立した正式リリースとして扱わない。次の機能追加・修正からv17とする。

#### 既定値の追加変更
- `exclude_ff00_fffd = true` をデフォルトとした。同梱TOML・設定項目省略時の既定値・エンジンの既定値を統一。
- 既存の `config.toml` に明示的な `false` がある場合は、その指定を保持する。既存ファイルの自動的な書き換えは行わない。
- 文字幅変換や既存フィルターの独立した動作を検証するテストでは、必要に応じて範囲フィルターを明示的に無効化する。既定値の検証テストを更新。
- 表示名・アプリのビルド番号・pkgレシートバージョンはv16のままとする。

#### 検証
- 最新の既定値変更パッチと統合パッチの適用、逆適用、dry-run、適用後のソース一致、TOMLとソースの既定値・版番号の静的確認：成功。追加のRust回帰テストは未実施。
- v15からの差分、元ソースからの統合、開発途中のv17からの版名修正パッチ：適用確認、dry-run、逆適用確認に成功。いずれも適用後のソースは一致。
- 版番号を埋め込む初期実装の疑似pkg生成で、番号更新時のアプリのビルド番号・pkgレシートバージョン・辞書同梱を確認。改訂版ではMakefileのdry-runで `CFBundleVersion=16`、`KarukanCustomVersion=ynpatch-v16` を確認し、ソース内の表記と一致することを確認。
- 実機のmacOS/Linuxビルド、Rust回帰テスト、実際の変換候補・pkgインストール動作は未確認。
- Pop!_OSで報告されたエラーへの修正は含まれていない（具体的なエラーログ未受領）。

### v15 — macOSのユーザー辞書インストール先を統一

#### 変更
- `make pkg` で同梱する沖縄辞書 `okinawa_dict.bin` のインストール先を、macOS標準のユーザー辞書ディレクトリに変更。
  - 変更後：`~/Library/Application Support/com.karukan.karukan-im/user_dicts/okinawa_dict.bin`
  - 従来の `~/.local/share/karukan-im/user_dicts/` はmacOSでの読み込み対象から除外。
- エンジンは `Settings::user_dict_dir()` が示す標準ディレクトリのみを読み込む。標準ディレクトリ内に旧名称 `okinawa-dic.bin` と新名称 `okinawa_dict.bin` が両方ある場合、新名称を優先して二重読み込みを防止する。旧名称しかない場合は読み込む。
- 旧配置先の既存ファイルはインストール時に自動削除・移動しない。必要な旧辞書は標準ディレクトリへ手動で移す。
- ユーザー辞書編集用の `user_dict.txt`、標準辞書 `dict.bin` の配置先、既存設定、学習履歴は変更しない。
- アンインストールスクリプトの完全削除（`--full`）では標準ディレクトリと旧配置先の両方を削除する。通常削除では辞書を保持する。README・設定コメントを更新。
- Linuxの辞書配置・読み込み処理は変更しない。
- macOSの辞書パス選択と新旧ファイル名の重複防止に関する回帰テストを更新。

#### 検証
- v14からの差分パッチ、元ソースへの統合パッチ、適用確認・dry-run・逆適用確認：成功。両パッチによる適用後のソースは一致。
- 疑似pkg作成・疑似インストール：新旧ファイル名の選択、スペースを含むユーザーパスへの配置、既存のユーザー辞書・設定・学習履歴の保持を確認。辞書不足・新名称ファイルが空の場合のビルド中断も確認。
- シェルスクリプトの構文確認：成功。
- macOS実機でのpkg生成・インストールとRust回帰テストは未実施。

### v14 — 沖縄追加辞書のファイル名変更

- pkgに同梱・インストールする沖縄追加辞書名を `okinawa-dic.bin` から `okinawa_dict.bin` に変更。
- ビルド時は `../../dicts/okinawa_dict.bin` を優先する。新名称が存在せず旧名称の空でない辞書がある場合も、pkg内では新名称に統一する。
- 必要な辞書の存在・空ファイルを確認してからpkgを作成する。新名称の辞書が空の場合には旧名称へ自動的に切り替えずエラーとする。
- 当時のmacOS追加辞書配置先で、新名称優先・旧名称互換を実装し、重複読み込み防止テストを追加。この配置先はv15で標準ディレクトリに変更された。
- 標準辞書名、設定、学習履歴は変更しない。

#### 検証
- 差分・統合パッチの適用確認、dry-run、逆適用確認、適用後のソース一致：成功。
- 新名称のみ・旧名称のみ・両方・両方なし・空の新名称の疑似pkg同梱テストとシェル構文確認：成功。
- macOS実機でのpkg生成・インストールとRust回帰テストは未実施。

### v13 — Unicode U+FF00〜U+FFFDの変換候補抑制

#### 追加・変更
- `config.toml` の `[conversion]` に `exclude_ff00_fffd` を追加。当時の既定値は `false`（v16の追加変更で `true` に変更）。
- `true` にするとU+FF00〜U+FFFDの範囲（両端を含む）の文字を1文字でも含む通常の変換候補を除外する。全角英数字、全角ASCII系記号、半角カナ・記号、半角ハングル、置換文字U+FFFDなどが対象。
- 既存の全角英数字・半角カナ個別フィルターは独立して設定でき、既定値は従来どおり `true`。
- 辞書・学習・予測・AIモデル・記号変換などの候補、ライブ変換、Ctrl+J／Space部分変換に適用する。
- 通常のAIモデル候補は文字幅整形後に判定する。ライブ変換・部分変換の暫定候補は整形前後を判定し、条件を満たす候補または元の読みにフォールバックする。
- 判定対象は候補本文であり、読み・説明文ではない。F6〜F10など明示的な文字種変換、直接入力、確定済み文字列は対象外。辞書や学習データは削除しない。
- 設定読み込みテスト1件、候補抑制関連テスト8件を追加。既存のGPU設定テストのTOML改行表記を修正。
- READMEと設定ドキュメント、同梱デフォルト設定を更新。

#### 検証
- 差分・統合パッチの適用後のソース一致を確認。
- 追加のRust回帰テストおよびmacOS/Linux実機動作は未確認。

### v12 — macOS・Linuxのユーザー辞書編集と再読み込み

#### 追加・変更
- macOSの入力メニューとLinux（fcitx5）のステータスメニューに「ユーザー辞書を開く...」「辞書を再読み込み」を用意。
- 編集対象を常に `user_dict.txt` に固定。他のテキスト辞書を自動選択しない。
- ディレクトリ・ファイルが存在しない場合のみ自動作成し、既存辞書の内容を上書きしない。
- UTF-8のMozc形式でユーザー辞書を編集できるように、初回作成時に書式のコメントを記録。
- macOSは既定の関連付けアプリ、Linuxは `xdg-open` により辞書ファイルを開く。
- macOSでは、未確定入力を終了した後に再読み込みを実行してエンジンサーバーを再起動する。入力途中の手動再読み込みは拒否する。
- Linuxでは、共有ユーザー辞書キャッシュを更新し、次の入力開始時から新しい辞書を使用する。AIモデルや学習履歴は初期化しない。
- 再読み込み時、既存の追加辞書を引き続き検索し、編集・追加・削除された項目を反映する。辞書読み込みが全て失敗した場合は直前のキャッシュを保持する。
- macOSの標準ユーザー辞書ディレクトリに加え、pkgが配置する `~/.local/share/karukan-im/user_dicts/okinawa-dic.bin` も読み込み対象に追加（v15でmacOS標準ディレクトリに統一）。
- 設定・辞書作成および再読み込みに関する回帰テスト3件を追加。
- これまでの採用済み変更を一つの統合パッチにまとめ、未修正ソースから直接適用できるようにした。

#### 検証
- 元ソースへのパッチ適用、差分チェック、dry-run、逆適用チェック、適用後のソース一致を確認。
- シェルスクリプトの構文、デフォルトTOML、FFIヘッダーの構文を確認。
- Rust・Swift・fcitx5のビルドと実機動作、および追加回帰テストの実行は未確認。

### v11 — Apple Silicon GPU推論（実験的）・デフォルト設定改善

#### 追加・変更
- Apple Silicon（macOS arm64）向け、llama.cppのGPUオフロード指定に対応。
- `config.toml` の既存の `[conversion]` に `gpu_layers` および `gpu_fallback` を追加。
- GPUオフロード層数をモデルキャッシュのキーに含め、CPUとGPU設定を区別。
- GPUモデル読み込みでエラーが返った場合、設定に応じCPUで再試行する。
- モデル読み込み時間と要求GPU層数をログに出力。
- Apple Silicon以外ではCPU推論を維持。
- 既定の `gpu_layers = 0`（CPU推論）、`gpu_fallback = true` を採用。
- ASCII記号の既定文字幅を全角から半角に変更（`ascii_symbol = "half"`）。日本語記号は全角、数字と空白は半角を維持。
- GPU設定のテストを追加し、デフォルト文字幅のテストを更新。

#### 注意
- Metalを含むビルド環境が必要。GPUへのオフロード指定だけで、実際にGPUで推論されたことは保証されない。
- CPUへのフォールバックはモデル読み込み時の戻り値としてのエラーが対象であり、推論時の障害やプロセスクラッシュを自動復旧する機能ではない。
- CPU・GPUの使用率、推論速度、メモリ使用量の改善は未測定。

### v10 — 部分変換中のカーソル移動改善
- 未確定の部分変換中に左右・Home・End・Ctrl+A/B/E/F を押すと、元の読みに戻してからカーソルを移動。
- 候補表示と一時的な区切り情報を解除し、新しいカーソル位置から再変換可能にする。
- 以前に部分確定した文字列、下線解除、学習情報を保持。
- キャンセルした候補を学習対象から除外。
- 回帰テスト2件追加、既存テスト1件修正。
- v9からの差分およびv8統合版からの直接更新パッチを用意。

### v9 — Space と Ctrl+J の併用
- カーソル途中の Space で左側の未確定部分を変換。
- 部分確定後の末尾では残りの未確定部分を変換。
- 通常の末尾変換、先頭での通常変換、候補切替、空白入力を維持する設計。
- Ctrl+J の既存操作を維持。設定追加不要。
- 旧統合パッチの partial.rs 収録漏れを補修。
- Space関連回帰テスト3件追加。

### v8 統合版 — インストーラー・アンインストーラー
- make pkg、build-karukan-pkg.sh を追加。
- Karukan.app、標準辞書 dict.bin、沖縄追加辞書（当時の名称：okinawa-dic.bin）を同梱。v14で okinawa_dict.bin に改名、v15で配置先を変更。
- アプリ配置後に辞書を所定の場所へ配置し、設定・学習履歴を保持。
- make uninstall、uninstall-karukan.sh を追加。通常削除・完全削除・ドライランに対応。
- AIモデルは同梱対象外。

### v8 — 学習処理の改善
- 部分確定した区間の元の読みを保持し、最終確定時に区間ごとと全体を学習。
- 漢字が混在する誤った読みキーの登録を防止。
- 通常変換経由の確定にも学習処理を連携。
- 部分変換時の学習候補優先、重複登録防止、編集済み区間の整合性改善。
- 学習関連テスト3件追加。

### v7 — 部分確定と表示制御
- Ctrl+J で左側のみ変換し、候補を即時表示。
- Enterや候補選択で部分確定。macOSでは確定部分の下線を解除。
- macOSでは未確定部分の下線を維持し、既確定部分を保持。
- Escapeで元の読みに復元。
- 部分確定区間の読み・変換結果を保持する仕組みを追加。
- macOS Swift側の marked text 表示を調整。

### v4 — 部分変換候補の操作改善
- 部分変換の状態管理モジュール partial.rs を導入。
- Spaceによる部分変換候補表示・切替。
- カーソル右側の読みとカーソル位置を保持。
- 連続した部分変換と確定済み文字列の保持を改善。
- 全体テスト427件合格（当時のユーザー報告）。

### v3 — 入力状態と文字種変換の改善
- 部分変換後の追加入力で右側の読みを保持し、ライブ変換との干渉を抑制。
- 通常変換状態から Ctrl+J で全体確定せず部分変換へ移行。
- Ctrl+K 後のひらがな入力復帰を改善。
- 明示的な文字種変換を候補幅フィルターから除外する処理を改善。
- 関連回帰テストを追加。

### v2 — 部分変換・カタカナ変換
- Ctrl+J によるカーソル左側のみの変換と右側の保持。
- Ctrl+K による未確定文字列の全角カタカナ変換。
- 部分変換区間の保持と入力バッファの改善。
- カーソル先頭での部分変換防止などのテスト追加。

### v1 — 候補フィルター
- 全角英数字、半角カタカナ・半角カナ記号・半角句読点を通常の変換候補から除外。
- config.toml の設定による切替に対応。

---

## v16時点の機能・仕様

### 1. 変換候補フィルター

通常の変換候補から全角英字、全角数字、半角カタカナ、半角カナ記号・句読点を既定で除外する。

| `[conversion]` の設定 | 既定値 | 効果（trueの場合） |
|---|---|---|
| `exclude_fullwidth_alphanumeric` | true | 全角英字・数字の候補を除外 |
| `exclude_halfwidth_katakana` | true | 半角カナ・半角カナ記号・句読点の候補を除外 |
| `exclude_ff00_fffd` | true | U+FF00〜U+FFFD（両端を含む）の文字を含む候補を除外 |

範囲フィルターは既定で有効。既存の `config.toml` に `false` と明示している場合は、その指定が優先される。有効にするには、`[conversion]` の既存項目を次の値に変更し、IMEを再起動する。

```toml
exclude_ff00_fffd = true
```

この範囲フィルター単独では、漢字・ひらがな・通常の全角カタカナ・U+3000〜U+303Fの日本語記号など範囲外の文字を除外しない。
AIモデルの通常候補は文字幅の整形後に判定する。例えば全角の「！」が幅設定で半角の「!」になれば、範囲フィルターでは除外されない。ライブ変換・部分変換の暫定候補では整形前の文字列も確認する。
F6〜F10等の明示的な文字種変換、直接入力・確定済み文字列はフィルターの対象外とする。辞書や学習履歴は削除しない。

### 2. 部分変換・文字種変換

| 操作 | 動作 |
|---|---|
| Ctrl+J | カーソル左側の未確定区間だけ変換し、候補を表示 |
| Space（カーソル途中） | Ctrl+Jと同様に左側未確定区間を変換 |
| Space（候補表示中） | 候補切替 |
| Space（通常の末尾変換） | 通常変換、または既確定区間がある場合は残った区間の変換 |
| Enter（部分変換中） | 選択候補の部分確定 |
| Enter（残りの変換完了後） | 全体確定 |
| Escape（部分変換中） | 変換前の読みに戻す |
| 左右・Home・End・Ctrl+A/B/E/F（部分変換中） | 未確定の変換状態を解除してカーソルを移動 |
| Ctrl+K | 未確定文字列の全角カタカナ変換 |

例：`しょうこう│かいぎしょ` → Ctrl+JまたはSpace → `商工│かいぎしょ` → Enterで部分確定 → 残りを変換・確定 → Enterで全体確定。

macOSでは部分確定した区間の下線を解除し、残りの未確定区間の下線を維持する。
Linuxの変換コアには部分変換処理が共通して適用されるが、fcitx5側の下線属性をmacOSと同様に表示するための専用変更はv16には含まれていない。

### 3. 学習機能

- 元のひらがな読みと変換結果の対応を保持する。
- 部分確定した区間と全体の読み・変換結果を最終確定時に学習する。
- 漢字が混在した誤った読みキー、重複記録、キャンセルした候補の学習を防止する。
- 通常変換と部分変換の学習候補を連携し、学習候補を優先する。

期待する学習データ例（実際には回数・最終学習時刻も記録される）：

```text
しょうこう	商工
かいぎしょ	会議所
しょうこうかいぎしょ	商工会議所
```

### 4. 主なデフォルト設定

以下はv16の同梱ソース `karukan-im/core/config/default.toml` からの抜粋。既存のユーザー設定ファイルとは異なる場合がある。

```toml
[conversion]
exclude_fullwidth_alphanumeric = true
exclude_halfwidth_katakana = true
exclude_ff00_fffd = true
strategy = "adaptive"
num_candidates = 9
n_threads = 4
gpu_layers = 0
gpu_fallback = true
live_conversion = true

[learning]
enabled = true
max_entries = 10000
max_surface_chars = 50

[display]
verbose = false
candidate_window = "always"

[symbol]
punctuation = "、。"
bracket = "「」"
slash = "・"
space = "half"

[width]
kana_symbol = "full"
ascii_symbol = "half"
digit = "half"
```

GPUオフロードの試験時は既存の `[conversion]` にある `gpu_layers` を変更する（0：CPU、4：一部、999：全層オフロード要求）。
標準設定はCPU推論のままとする。設定変更後はエンジンの再起動が必要。

### 5. ファイルの保存場所

| 用途 | macOS | Linux（既定パス） |
|---|---|---|
| 設定 | `~/Library/Application Support/com.karukan.karukan-im/config.toml` | `~/.config/karukan-im/config.toml` |
| 標準辞書 | `~/Library/Application Support/com.karukan.karukan-im/dict.bin` | `~/.local/share/karukan-im/dict.bin` |
| 編集用ユーザー辞書 | `~/Library/Application Support/com.karukan.karukan-im/user_dicts/user_dict.txt` | `~/.local/share/karukan-im/user_dicts/user_dict.txt` |
| 沖縄追加辞書 | `~/Library/Application Support/com.karukan.karukan-im/user_dicts/okinawa_dict.bin` | `~/.local/share/karukan-im/user_dicts/okinawa_dict.bin`（手動配置例） |
| 学習データ | `~/Library/Application Support/com.karukan.karukan-im/learning.tsv` | `~/.local/share/karukan-im/learning.tsv` |

LinuxではXDG環境変数の設定に応じてパスが変わる。ユーザー辞書編集メニューは通常の辞書検索先にある `user_dict.txt` を開く。

macOSの追加辞書は標準のユーザー辞書ディレクトリから自動読み込みする。新旧の沖縄辞書名が同じ標準ディレクトリにある場合、新名称を優先する。旧配置先に残っている辞書は自動読み込みしない。v15のpkgを新たにインストールすれば沖縄辞書は新しい配置先へ入る。旧配置先に独自の辞書がある場合は、上書きに注意しながら必要なファイルを手動で移すこと。

Mozc形式の入力例（UTF-8、タブ区切り）：

```text
# 読み(ひらがな)<TAB>単語<TAB>品詞
みやこじま	宮古島	地名
しょうこうかいぎしょ	商工会議所	名詞
```

編集・保存後は「辞書を再読み込み」を実行する。Linuxでは `xdg-open` が必要。

### 6. macOSインストール用pkg

`make pkg` により `Karukan-with-dicts.pkg` を作成する。

macosディレクトリを基準とした辞書の配置元：
- `../../dicts/dict.bin`
- `../../dicts/okinawa_dict.bin`（新名称がない場合は旧名称 `../../dicts/okinawa-dic.bin` も使用可能）

インストーラーは本体を `~/Library/Input Methods/Karukan.app` に配置した後、次の場所に辞書を配置する。

- 標準辞書：`~/Library/Application Support/com.karukan.karukan-im/dict.bin`
- 沖縄追加辞書：`~/Library/Application Support/com.karukan.karukan-im/user_dicts/okinawa_dict.bin`

ビルド時に旧名称の沖縄辞書を使用した場合も、インストール時のファイル名は必ず `okinawa_dict.bin` となる。
辞書のインストールは同梱ファイルから行うため、その処理にネット接続は不要。
既存の設定と学習履歴を維持する。同名の同梱辞書は上書きする。
AIモデルはpkgに含まれず、モデルのキャッシュがない場合は初回利用時等にネット接続が必要になることがある。
v16ではpkgのレシートバージョンを `1.16` とし、pkgのファイル名 `Karukan-with-dicts.pkg` は変更しない。

### 7. macOSアンインストール

`uninstall-karukan.sh` と `make uninstall` に対応。

- 通常削除：本体および関連プロセスを対象とし、設定・辞書・学習履歴を保持。
- `--full`：設定・辞書・学習履歴も完全削除する。旧バージョンのユーザー辞書配置先も削除対象とする。
- `--system`：システム側のインストーラー登録情報等を削除する（管理者権限が必要）。
- `--dry-run`：削除対象を表示するだけで実際には削除しない。
- Hugging Faceの共有モデルキャッシュは削除しない。

完全削除はデータを失うため、必要に応じバックアップし、入力ソースをABC等に切り替えてから実行する。

```bash
make uninstall

# 完全削除の対象確認
bash uninstall-karukan.sh --full --system --dry-run

# 完全削除
bash uninstall-karukan.sh --full --system
```

### 8. 適用とビルド

最新統合パッチ（v16改訂版）は未修正の `karukan-main(1).zip` から展開したソースに適用する。
既に個別パッチを適用済みのソースに重ねて適用しないこと。

```bash
cd karukan-main
git apply --check ../karukan-merged-v16-default-ff00.patch
git apply ../karukan-merged-v16-default-ff00.patch
```

v15を適用済みの場合は統合パッチの代わりに差分を適用する。

```bash
git apply --check ../karukan-v15-to-v16-revised.patch
git apply ../karukan-v15-to-v16-revised.patch
git apply --check ../karukan-v16-default-ff00.patch
git apply ../karukan-v16-default-ff00.patch
```

開発途中の旧v17を適用済みのソースには、以下を適用する（修正内容を維持して版名を正式なv16に統一）。

```bash
git apply --check ../karukan-v17-to-v16-revised.patch
git apply ../karukan-v17-to-v16-revised.patch
git apply --check ../karukan-v16-default-ff00.patch
git apply ../karukan-v16-default-ff00.patch
```

v16改訂版を適用済みの場合は、以下の既定値変更パッチのみを適用する。

```bash
git apply --check ../karukan-v16-default-ff00.patch
git apply ../karukan-v16-default-ff00.patch
```

macOS：

```bash
cd karukan-im/macos
make test
make pkg
```

Linux（fcitx5、システムインストール例）：

```bash
cd karukan-im/fcitx5/fcitx5-addon
cmake -B build -DCMAKE_INSTALL_PREFIX=/usr
cmake --build build -j
sudo cmake --install build
fcitx5 -r -d
```

macOSの主なMakefileターゲット：

| コマンド | 内容 |
|---|---|
| `make` | ビルド |
| `make bundle` | アプリ生成 |
| `make install` | 通常インストール |
| `make pkg` | 辞書同梱pkg生成 |
| `make uninstall` | 通常アンインストール |
| `make test` | テスト |
| `make clean` | ビルドファイル削除 |

### 9. バージョン番号の管理・確認

「ばーじょん」と入力し、変換すると次の候補を表示する。

```text
Karukan-0.1.0 ynpatch-v16
```

| 項目 | 現行の表記・値 |
|---|---|
| 上流バージョン（Cargo / CFBundleShortVersionString） | 0.1.0 |
| カスタム版番号（CUSTOM_VERSION） | 16 |
| 変換候補 | Karukan-0.1.0 ynpatch-v16 |
| CLIのバージョン | 0.1.0 ynpatch-v16 |
| macOS CFBundleVersion | 16 |
| macOS KarukanCustomVersion | ynpatch-v16 |
| macOS pkgレシートバージョン | 1.16 |
| Linux fcitx5アドオン Version | 0.1.0.16 |

パッケージ作成者がベースバージョンを上書きしている場合は、CLIや変換候補の先頭部分もそれに従うが、末尾のカスタム版番号は付加される。起動ログにはGitコミット情報も別途出力される。

macOSではインストール済みのエンジン、アプリ、pkgの版を以下で確認できる。

```bash
"$HOME/Library/Input Methods/Karukan.app/Contents/MacOS/karukan-imserver" --version
/usr/libexec/PlistBuddy -c 'Print :KarukanCustomVersion' "$HOME/Library/Input Methods/Karukan.app/Contents/Info.plist"
pkgutil --pkg-info com.karukan.app-with-dicts
```

Linuxでは「ばーじょん」の変換候補、起動ログ、fcitx5-diagnoseのアドオン情報で確認する。

カスタム版番号の管理ファイルはソースの `karukan-engine/CUSTOM_VERSION`。正式な次回版は17とする。番号更新後は再ビルドと再インストール、IMEの再起動を行う。

---

## 検証状況

| 対象 | 結果 |
|---|---|
| v4の全体回帰テスト | 427件合格との当時のユーザー報告 |
| v10の文章入力 | 良好とのユーザー報告 |
| v12統合パッチの元ソースへの適用 | 成功 |
| v12のgit apply --check、patch --dry-run、逆適用確認 | 成功 |
| v12適用後のソース一致・差分検査 | 成功 |
| v13の差分・統合パッチ適用後のソース一致 | 成功 |
| v14〜v15の差分・統合パッチ適用、dry-run、逆適用確認、ソース一致 | 成功 |
| v14〜v15の辞書選択・pkg同梱の疑似テスト | 成功 |
| v15の疑似インストール：標準ディレクトリへの配置、既存データ保持 | 成功 |
| v16改訂版：差分・統合・版名修正パッチの適用、dry-run、逆適用確認、ソース一致 | 成功 |
| v16初期実装：版番号の疑似pkg生成試験（番号更新・辞書同梱） | 成功 |
| v16改訂版：版番号、表示形式、Makefile dry-runの確認 | 成功（静的確認） |
| v16の既定値更新：パッチ適用・ソース一致・設定と版番号の静的確認 | 成功 |
| pkg作成・postinstall・アンインストールスクリプト構文 | 成功 |
| デフォルトTOML・FFIヘッダー構文 | 成功 |
| v12〜v16の追加Rust回帰テスト・macOS/Linuxビルド | 未実施 |
| v16の実際のpkg生成・インストール、Linuxの辞書メニュー動作 | 実機未確認 |
| Apple SiliconのMetal推論・性能比較 | 実機未確認 |
| Pop!_OSのエラー | 未解決・詳細ログ未受領 |

本履歴は以前の変更履歴、各パッチ、v16改訂版の統合ソースおよび開発時の検証記録に基づく。
ここでいう「変更」は統合パッチへの収録を指し、未検証機能の実機動作を保証するものではない。
