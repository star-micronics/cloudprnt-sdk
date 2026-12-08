# CPUtil

- [English](../README.md)

1. [概要](#1-概要)
2. [適用](#2-適用)
3. [使用方法](#3-使用方法)
4. [制限事項](#4-制限事項)
5. [OSSライセンス情報](#5-ossライセンス情報)
6. [著作権](#6-著作権)
7. [変更履歴](#7-変更履歴)

## 1. 概要

cputil は、.NET Framework または .NET Core ベースではない CloudPRNT サーバーの実装に役立つ
便利なバックエンドツールとして機能することを目的としています。
`StarMicronics.CloudPRNT-Utility` / `StarMicronics.StarDocumentMarkup-Utility` .NET API の
コマンドラインフロントエンドであり、外部プロセスを起動できる任意の言語 / 環境（PHP、Python、
Node.js、Perl、Lua など）から利用できます。

ASP.NET / ASP.NET Core でサーバーを実装する場合は、cputil を呼び出すのではなく
NuGet パッケージを直接参照してください。

対応プラットフォームおよび対象プリンタは [2. 適用](#2-適用) を参照ください。

詳細な説明は、Star CloudPRNT プロトコルガイドを参照ください。
(https://star-m.jp/products/s_print/sdk/StarCloudPRNT/manual/ja/cputil.html)

## 2. 適用

本ソフトウェアは現在、以下のプラットフォームに対応しています。

- Windows x64
- Linux x64
- Apple macOS x64 / arm64

cputil は、.NET 10 を用いて実装しております。

対象の CloudPRNT クライアント対応プリンタは、Star CloudPRNT プロトコルガイドの「対応プリンター」を参照ください。
(https://star-m.jp/products/s_print/sdk/StarCloudPRNT/manual/ja/index.html#compatiblePrinters)

## 3. 使用方法

Star CloudPRNT プロトコルガイド - CPUtil ページを参照してください。
(https://star-m.jp/products/s_print/sdk/StarCloudPRNT/manual/ja/cputil.html)

## 4. 制限事項

1. 画像の変換には、cputil と同じフォルダーにある SkiaSharp のネイティブライブラリ
   （Windows: `libSkiaSharp.dll` / Linux: `libSkiaSharp.so` / macOS: `libSkiaSharp.dylib`）が必要です。
   cputil を別の場所へ移動またはコピーする場合は、このファイルも同じフォルダーに置いてください。
   同じフォルダーに無い場合、画像を変換できません
   （Star ドキュメントマークアップに含まれる画像は、印刷されません）。

## 5. OSSライセンス情報

cputil パッケージは以下の OSS ライセンスを含むライブラリを使用しております。

- .NET core (MIT License) : https://github.com/dotnet/core/blob/master/LICENSE.TXT
- SkiaSharp (MIT License) : https://github.com/mono/SkiaSharp/blob/main/LICENSE.md
- Newtonsoft.Json (MIT License) : https://github.com/JamesNK/Newtonsoft.Json/blob/master/LICENSE.md
- FSharp.Core (MIT License) : https://github.com/dotnet/fsharp/blob/main/License.txt

SkiaSharp のネイティブライブラリ (libSkiaSharp) は、サードパーティのソフトウェアを含んでおります。
それらの著作権表示およびライセンスは、cputil パッケージに同梱の SkiaSharp_THIRD-PARTY-NOTICES.txt をご参照ください。

## 6. 著作権

スター精密（株）Copyright 2020

## 7. 変更履歴

[CHANGELOG_JP.md](CHANGELOG_JP.md) を参照してください。
