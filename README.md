# SGS Taipings 非公式日本語化

**SGS Taipings**（Steam 版）を日本語で遊ぶための非公式パッチです。

> [!IMPORTANT]
> - これは有志による**非公式**の日本語化です。開発元（Strategy Game Studio）・販売元の**公認ではありません**。
> - 日本語化による不具合を**開発元・販売元に問い合わせないでください**。おかしいと思ったら、まず日本語化を外して英語でも起きるか確かめてください。
> - 利用は自己責任でお願いします。

## どこを日本語にするか

- ゲームには画面（メニュー・設定など）用の日本語がもともと入っていますが、**シナリオの文章（部隊・カード・イベントの説明など 約7,200行）は英語のまま**です。
- このパッチはシナリオの文章を日本語にします。画面の日本語はゲームのものをそのまま使い、未訳だった2行だけ足します。

## 使い方

### 1. ダウンロード

1. このページ右側の **Releases** から、いちばん新しいリリース（Latest）を開く
2. **Assets** にある **`Taipings_JA.zip`** をクリックしてダウンロード

### 2. 展開

1. ダウンロードした `Taipings_JA.zip` を右クリック →「**すべて展開**」
2. 展開先はどこでも構いません（デスクトップなど）。`Taipings_JA` フォルダが1つできます

> ZIP を開いたまま中の exe を直接実行すると、データが見つからず失敗します。必ず展開してから実行してください。

### 3. 日本語化する

1. **ゲームを終了**しておく（起動中だと日本語化できません）
2. `Taipings_JA` フォルダの **`Taipings_JA.exe`** をダブルクリック
3. 「Windows によって PC が保護されました」と出たら、「**詳細情報**」→「**実行**」を押す
   （署名のない exe なので表示されます）
4. 黒い画面が開き、次のように進みます（数秒）

   ```
   === SGS Taipings 日本語化（非公式） v1 ===
   ゲーム: C:\Program Files (x86)\Steam\steamapps\common\SGS Taipings
   1/2 画面の文章: ゲームに元からある日本語 1293 行はそのまま、訳の手直し 2 行
   2/2 シナリオの文章: 日本語 7170 行 / 英語のまま 283 行
   完了しました。
   ```

5. 「完了しました」と出たら Enter キーで閉じる
6. ゲームを起動し、設定の言語で **「日本語」** を選ぶ

### 元に戻す（英語に戻す）

ゲームを終了して、`Taipings_JA` フォルダの **`restore.cmd`** をダブルクリックします。
戻せないときは、Steam でゲームを右クリック →「プロパティ」→「インストール済みファイル」→「ゲームファイルの整合性を確認」で元に戻ります。

### ゲームがアップデートされたら

ゲームの更新で日本語化が外れることがあります。もう一度 **`Taipings_JA.exe`** を実行してください。
更新で英語の文が変わった所・増えた所は、自動で英語のまま表示します。

### 更新履歴

- **v1**（2026-11-27）: 最初の版

### うまくいかないとき

| 表示・症状 | 対処 |
|---|---|
| ゲームのフォルダが見つかりませんでした | 黒い画面に「SGS Taipings」フォルダ（中に 64Bits と Scenarios があるフォルダ）をドラッグ＆ドロップして Enter |
| ゲームが起動中です | ゲームを終了してから実行する |
| ファイルに書き込めませんでした | exe を右クリック →「管理者として実行」 |
| 一部が英語のまま | 内部用の名前など、または ゲームの更新で英語が変わった所です |
| ゲームの表示や動作がおかしい | `restore.cmd` で英語に戻して同じことが起きるか確かめる。英語でも起きなければ日本語化の問題なので、開発元ではなくこのリポジトリの Issues へ |

## 仕組み

- この配布物に**ゲームのデータは入っていません**。中身は自前の訳文とツールだけです。
- ツールはあなたの PC のゲームの言語ファイル（`localization.csv`。画面用とシナリオ用の2つ）に「Japanese」の列を書き込みます。ほかの言語の列はそのままです。元のファイルは `.jabak` として同じ場所に残します。
- ほかの MOD は使いません。外部との通信もしません。

## 翻訳について

- AI 翻訳をもとにしたものです。おかしな訳があれば Issues でお知らせください。

## 同梱物とライセンス

`Taipings_JA.exe` は Python を PyInstaller でまとめたものです。ライセンスは ZIP の `licenses` フォルダにあります。

---

## English

Unofficial Japanese translation of the scenario texts (units, cards, events) for **SGS Taipings** (Steam). The game's own interface already includes Japanese; this patch adds Japanese for the scenario file, which has none.

- This is an **unofficial** fan translation, **not endorsed** by the developer or the publisher. Please do not report problems caused by it to them. Use at your own risk.

Download `Taipings_JA.zip` from **Releases**, extract it, close the game, and run `Taipings_JA.exe`. Then choose 「日本語」 in the game's language settings.
The package contains no game files. The tool adds a "Japanese" column to the game's `localization.csv` files on your PC and keeps the originals as `.jabak`; run `restore.cmd` to restore them, and re-run the exe after game updates.
