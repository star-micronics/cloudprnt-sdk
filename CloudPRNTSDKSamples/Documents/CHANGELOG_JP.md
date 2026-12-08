- [English](../CHANGELOG.md)

# 変更履歴

## 3.0.0 (2026-12-04)

- 依存パッケージ (CloudPRNT-Utility / StarDocumentMarkup-Utility) を 3.0.0 へ更新
  - 画像処理のためのライブラリを SixLabors.ImageSharp から SkiaSharp へ変更
  - 変更による影響は、Star CloudPRNT プロトコルガイドの CPUtil のページを参照
    (https://star-m.jp/products/s_print/sdk/StarCloudPRNT/manual/ja/cputil.html)
- パッケージに SkiaSharp のネイティブライブラリ (libSkiaSharp) を同梱
- .NET のバージョンを .NET 8.0 から .NET 10 へ更新

## 2.1.0 (2026-09-15)

- 終了コードをサポート
  - 0 : 正常終了
  - 1 : 実行時エラー
  - 2 : 使い方の誤り

## 2.0.1 (2025-08-27)

- 依存パッケージ (StarDocumentMarkup-Utility) の不具合修正に伴うアップデート
  - JPEG 画像を変換元データに指定するとエラーが発生する問題を修正

## 2.0.0 (2025-05-19)

- 以下のコマンドオプションを追加
  - 300dpi
  - text-mag-1_5x
- 不具合修正
  - 透過情報を含む画像を入力したとき、意図しない印字結果になることがある問題を修正

## 1.2.0 (2025-03-10)

- 「decode」コマンド : 「-template」コマンドオプションによりテンプレート印刷機能をサポート
- .NET フレームワークを .NET 6.0 から .NET 8.0 へ更新
- 画像処理のための SixLabors.ImageSharp ライブラリを V1.0.4 から V2.1.9 へ更新
- 以下の Star ドキュメントマークアップタグをサポート
  - `[buzzer]`
  - `[drawer]`
  - `[fixedWidth]`
  - `[linespacing]`
  - `[templateArray]`
- Star ドキュメントマークアップタグ `[column]` の variable-left オプションをサポート

## 1.1.2 (2022-04-28)

- SixLabors.ImageSharp ライブラリを .NET 6.0 環境に対応するため V1.0.2 から V1.0.4 へ更新
- Newtonsoft.Json ライブラリを V12.0.3 から V13.0.1 へ更新
- .NET フレームワークを .NET Core 3.1 から .NET 6.0 へ更新

## 1.1.1 (2021-01-18)

- 画像処理のための SixLabors.ImageSharp ライブラリを V100-beta007 から V1.0.2 へ更新
- .NET Core フレームワークを V2.1 から V3.1 へ更新
- `[image]` タグにおける指定できる埋込みデータ URL 長を改善
- UTF8 コードページをサポートしていない機種のための sbcs コマンドオプションをサポート

## 1.1.0 (2020-06-17)

- キャッシュドロワー制御のための「drawer」コマンドオプションをサポート
- ブザー制御のための「buzzer」コマンドオプションをサポート
- 埋め込みデータ URL を `[image]` タグでサポート
- 白黒反転印字のための `[negative]` タグをサポート
- 倒立印字のための `[invert]` タグをサポート

## 1.0.0 (2019-11-05)

- 初版リリース
