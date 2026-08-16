# CLAUDE.md

このファイルは、Claude Code をはじめとする AI アシスタントがこのリポジトリで作業するためのガイドです。

## プロジェクト概要

Go 言語で実装した ファミリーコンピュータ（NES）エミュレータです。
[NES Emulator From Scratch](https://bugzmanov.github.io/nes_ebook/chapter_1.html)（Rust 版）を Go に移植する形で実装しており、Go 学習が主目的です。

現在動作するのは **6502 CPU エミュレーション + スネークゲームのデモ** までです。PPU / APU / マッパー / 実 ROM の読み込みは未実装で、`internal/rom` は iNES ヘッダのパースのみ行います。

- Go 1.25.0（`go.mod` の `go` ディレクティブ）
- 主要依存: [Ebiten v2](https://github.com/hajimehoshi/ebiten)（描画・入力）、[Colly](https://github.com/gocolly/colly)（命令表スクレイピング）、[Testify](https://github.com/stretchr/testify)（テスト）

## よく使うコマンド

```bash
# スネークゲームを実行（Ebiten のウィンドウが開く）
go run cmd/famicom/main.go

# テスト全体
go test ./...

# ヘッドレス環境（X11 の開発ヘッダが無い環境）で実行可能なテストのみ
go test ./internal/cpu/... ./internal/rom/...

# 単一のテストを実行
go test ./internal/cpu/ -run Test_ADC_SetCarryFlag -v

go vet ./...
gofmt -l .
```

### 環境に関する注意

- `internal/game` と `cmd/famicom` は Ebiten 経由で cgo / X11 に依存します。X11 の開発ヘッダ（`libxrandr-dev` など）が無い環境では `X11/extensions/Xrandr.h: No such file or directory` でビルドに失敗します。**この失敗はコード側の問題ではありません。** CPU / ROM のロジックを変更した場合は `go test ./internal/cpu/... ./internal/rom/...` で検証してください。
- `cmd/opcode_scraper` のテスト（`Test_scrape`）は `https://www.nesdev.org/` へ**実際にネットワークアクセス**します。オフライン環境では失敗します。
- CI で自動テストは実行されていません。`.github/workflows/claude.yaml` は `@claude` メンションに反応する Claude PR Assistant のみです。

## アーキテクチャ

依存の向きは一方向です。

```
cmd/famicom/main.go
   │  ROM を組み立て → Bus を作り → CPU を生成 → goroutine で cpu.Run()
   │  Ebiten のメインループ（game）は同じ CPU の Bus を読み書きする
   ▼
internal/cpu   ── Bus インターフェース経由でのみメモリにアクセス
   ▼
internal/bus   ── アドレスのミラーリングと ROM/RAM の振り分け
   ├─▶ internal/memory  (64KB のフラットな配列)
   └─▶ internal/rom     (iNES ヘッダのパース結果)

internal/game  ── CPU の Bus を直接読み書きして描画・入力を行う
```

### internal/cpu

- `cpu.go`: `CPU` 構造体（`ProgramCounter` のみ公開、レジスタ・ステータスは非公開）と `Load` / `Reset` / `Run` / `LoadAndRun`。
  - `Load(program)` はプログラムを **RAM の 0x0600** に展開します。リセットベクタは書き込みません（カートリッジ ROM 側が持つ想定）。
  - `Reset(position)` は `position` を**リセットベクタのアドレスとして**読み、その中身を PC に設定します（通常は `0xFFFC`）。
  - `Run()` は 1 命令ごとに `time.Sleep(10 * time.Microsecond)` を挟むループです。命令が error を返すとログを出してループを抜けます。サイクル数（`instruction.cycles`）は保持しているだけで、タイミング制御には**使っていません**。
- `opcodes.go`: 56 種類の命令をすべて `func (cpu *CPU) XXX(mode addressingMode) error` の形で実装。末尾に `getOperandAddress`、スタック操作（`pushStack` 等）、フラグ更新ヘルパー（`updateZeroAndNegativeFlags` 等）があります。
  - `BRK` は `errors.New("BRK called")` を返すことで `Run()` を停止させる仕組みです（テストのプログラム末尾に `0x00` を置くのはこのため）。
  - `JSR` / 分岐命令は `Call` 側で `PC += bytes - 1` される前提でアドレスを調整しています。この相互作用を壊さないよう注意してください。
- `instructions.gen.go`: **自動生成ファイル。手で編集しないこと**（後述）。オペコード → `instruction` のマップと、命令名で分岐する `Call` を持ちます。
- `status.go`: ステータスレジスタを `byte` の named type にし、`c()` / `setC(bool)` のような 1 文字メソッドでフラグを操作します。
- `stack_pointer.go`: スタックポインタ。`toAddress()` が `0x0100 + sp` を返します。初期値は `0xFF`。

### internal/bus

`Bus` はインターフェースで、CPU はこれ越しにしかメモリを触りません。テストでも実装（`bus.NewBus`）をそのまま使っています。

- `0x0000`–`0x1FFF`: RAM。`address & 0b0000_0111_1111_1111` でミラーリング。
- `0x2000`–`0x3FFF`: PPU レジスタ。**未実装**（マスク結果が 0 のままアクセスされます）。
- `0x8000`–`0xFFFF`: PRG ROM。読み込みは `ReadPrgROM`（1 ページ = 16KB のときは `0xC000` 側にミラー）、書き込みは `panic` します。
- 範囲外のアドレスは `log.Println` して 0 を返す／無視します。

### internal/game

Ebiten の `Update` / `Draw` / `Layout` を実装します。CPU とは**共有メモリ経由**でやり取りします（CPU は別 goroutine で走っています）。

- `0xFF`: 入力。W/A/S/D をそれぞれ ASCII の `0x77` / `0x61` / `0x73` / `0x64` として書き込みます。
- `0xFE`: 乱数。毎フレーム 1–15 を書き込みます。
- `0x0200`–`0x05FF`: 32×32 のフレームバッファ。1 バイト = 1 ピクセルで、`board.go` の `c()` が色に変換します。
- 画面は 32×32 を 10 倍に拡大した 320×320（`game.ScreenSize`）。

### internal/rom

`NewROM(raw []byte)` が iNES 1.0 のヘッダをパースします。NES 2.0 は非対応でエラーを返します。トレーナー領域のスキップ、マッパー番号、ミラーリング種別まで解釈しますが、**マッパーの挙動自体は実装していません**。

### cmd/famicom

スネークのマシンコードを `code` 変数に直接埋め込んでいます。`newSnakeROM()` はリセットベクタ（`0xFFFC` → `0x0600`）だけを持つ最小の iNES イメージを合成します。実 ROM ファイルの読み込み機能はまだありません。

## 命令表の自動生成

`internal/cpu/instructions.gen.go` は `cmd/opcode_scraper` が生成します。

```bash
cd cmd/opcode_scraper
go generate ./...   # = go run . && gofmt -w ../../
```

スクレイパは https://www.nesdev.org/obelisk-6502-guide/reference.html の HTML テーブルを**テーブルの出現順とインデックス**に依存して解析します（`table == 1` が命令名一覧、以降は偶数がステータス表・奇数がアドレッシングモード表）。ページ構造が変わると壊れます。

> **注意: テンプレートと生成物に差分があります。**
> `cmd/opcode_scraper/opcodes.go.tmpl` は `cpu.programCounter`（非公開）を参照していますが、実際のフィールドは `CPU.ProgramCounter`（公開）です。現状のまま再生成すると `internal/cpu` がコンパイルできなくなります。再生成が必要な場合は、先にテンプレート側を `cpu.ProgramCounter` に直してください。

## コーディング規約

コードから読み取れる既存の慣習に合わせてください。

- **コメント・ドキュメント・コミットメッセージは日本語**。ただし識別子と 6502 の用語は英語のままです。
- 数値リテラルは桁区切りのアンダースコアを多用します: `0xFF_FC`、`0b0000_0111_1111_1111`、`0x1_00_00`。ビット演算を伴う箇所では 2 進数リテラルが好まれます。
- 8bit 値は `uint8` ではなく `byte` を使います（`bf0a7cf replace type uint8 to byte`）。
- `return` の前に空行を 1 行入れるスタイルが徹底されています。
- コンストラクタは `NewXxx`。`NewBus` / `NewGame` などは**非公開型のポインタ**を返します（`bus`、`game`）。公開したいのは振る舞いだけ、という方針です。
- パッケージ外に出す必要のないものは公開しません（CPU のレジスタ、`status`、`stackPointer` など）。
- `internal/cpu/opcodes.go` の命令はアルファベット順に並べます（`e4cf15e sort alphabetically`）。
- `gofmt` に従ってください。lint ツールの設定ファイルはありません。
- 既存のファイル名 `internal/memory/memroy.go` は綴りが誤っていますが、既存のまま残しています（改名する場合は別コミットで）。

## テストの書き方

- **`internal/cpu`**: 1 テスト 1 関数のフラットなスタイル。命名は `Test_<命令>_<検証内容>`（例: `Test_ADC_SetCarryFlag`）。共通の下準備はテストファイル内の `validrom` と `loadForTest` を使います。

  ```go
  memory := memory.NewMemory()
  rom, _ := rom.NewROM(validrom)
  cpu := NewCPU(bus.NewBus(&memory, rom))
  cpu.loadForTest([]byte{0x69, 0b1111_1111, 0x00}) // 末尾の 0x00 = BRK で Run を止める
  cpu.Reset(0x00_00)
  cpu.registerA = 0b0000_0001
  cpu.Run()

  assert.True(t, cpu.status.c())
  assert.Equal(t, byte(0b0000_0000), cpu.registerA)
  ```

  `loadForTest` はプログラムを `0x0300` に置き、`0x0000` にそのアドレスを書いてリセットベクタ代わりにします（`cpu.Load` の `0x0600` とは異なる点に注意）。
- **`internal/rom`**: テーブルドリブンテスト（`tests := []struct{ name; args; want; wantErr }`）+ `reflect.DeepEqual`。
- アサーションは `github.com/stretchr/testify/assert` を使います。
- `internal/bus`、`internal/memory`、`internal/game` にはテストがありません。

## Git 運用

- コミットメッセージは日本語で、Conventional Commits 風のプレフィックスを付けます: `fix(cpu): ...`、`docs: ...`、`feat: ...`。プレフィックスなしの短い英語コミット（`impl SBC` など）も初期には混在しています。
- 作業ブランチは `feature/...` または `claude/...` を切り、`main` へは Pull Request でマージします。`main` に直接コミットしないでください。
- `@claude` を Issue / PR コメントに含めると `.github/workflows/claude.yaml` の GitHub Action が起動します。

## 変更時の注意点

- CPU の命令を追加・修正したら、対応するテストを `internal/cpu/cpu_test.go` に追加してください。フラグ（C / Z / N / V）の挙動は個別に検証する慣習です。
- `Call` の `PC += bytes - 1` は全命令に共通で適用されます。ジャンプ・分岐系を触るときはこのオフセットを念頭に置いてください。
- `internal/game` と `cpu.Run()` は別 goroutine から同じメモリを触ります。排他制御は入っていません。同期に関わる変更をする場合は `go test -race` を検討してください。
- PPU / APU / マッパーは未実装です。これらに触れるアドレス範囲（`0x2000`–`0x3FFF` など）は現状サイレントに無視されます。
