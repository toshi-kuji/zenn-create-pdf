---
title: "StableチャンネルのままFlutterデスクトップを利用する"
emoji: "🖥️"
type: "tech"
topics: ["flutter"]
published: false
published_at: "2021-03-31 14:54"
# original_url: https://zenn.dev/inari_sushio/articles/27f89816536be0
# updated_at: 2021-08-31T18:52:23.557+09:00
# liked_count_snapshot: 6
# wayback_url: https://web.archive.org/web/20230326142935id_/https://zenn.dev/inari_sushio/articles/27f89816536be0
---

:::message
**2026年12月（Flutter 3.50 / Dart 3.14 時点）更新**

本記事は **2021年3月** に公開した記事を、**2026年12月（Flutter 3.50 / Dart 3.14 時点）** にアップデートしたものです（スクリーンショットや一部表現は公開当時のままです）。

公開当時は Beta スナップショットでしたが、**Windows は Flutter 2.10、macOS・Linux は Flutter 3.0 以降 Stable で正式サポート済み**であり、現在は `flutter config --enable-*-desktop` やチャンネル切り替えなしで標準利用できます。また Flutter 3.47 以降、デスクトップでも **Impeller** がデフォルトのレンダラーです。
:::

https://docs.flutter.dev/platform-integration/desktop

上記公式ドキュメントをベースに最新仕様へ更新した内容です。

> （ライセンス情報）
>
> Except as otherwise noted, this work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/deed.ja).

## 現在のサポート状況（Flutter 3.50）

Windows / macOS / Linux のデスクトップサポートはすべて Stable チャンネルに統合済みです。新規に `flutter create` を実行すると、各プラットフォームのディレクトリが標準で生成されます。

## 必要なもの

Flutter でデスクトップアプリを開発するには以下が必要です。

- Flutter SDK（Stable チャンネル — 2026年12月時点の最新は **3.50.3**）
- オプション: Flutter をサポートする IDE（VS Code / Android Studio など）

### 追加で必要なもの（Windowsの場合）

- [Visual Studio](https://visualstudio.microsoft.com/downloads/)（Visual Studio *Code* ではありません）を "Desktop development with C++" ワークロードと一緒にインストールします。デフォルトのコンポーネントもすべて入れてください。

### 追加で必要なもの（macOSの場合）

- [Xcode](https://developer.apple.com/xcode/)（最小対応 OS は Flutter 3.47 以降 macOS 12+）
- パッケージ管理は **Swift Package Manager (SPM)** が推奨・デフォルト化されています（CocoaPods trunk は 2026年12月に読み取り専用化されるため、Flutter 3.50 では SPM 無効時に警告が出ます）。

## 新規プロジェクトの作成

### 環境の確認

各デスクトップターゲットは標準で有効になっていますが、無効化されている場合のみ以下で有効化します。

```terminal
$ flutter config --enable-windows-desktop
$ flutter config --enable-macos-desktop
$ flutter config --enable-linux-desktop
```

デバイスが認識されているか確認します。

```terminal
$ flutter devices
```

問題がないか `flutter doctor` で確認してください。

```terminal
$ flutter doctor
```

仮に `flutter doctor` が開発対象ではないプラットフォームの問題を挙げていても無視して大丈夫です。たとえば Linux デスクトップアプリだけを作るなら Android Studio / Android SDK は不要です。

### プロジェクトの作成と実行

#### IDEでの実行

IDE 上で新規プロジェクトを作成し、デバイスのプルダウンから **Windows (desktop)**、**macOS (desktop)**、**Linux (desktop)** のいずれかを選んで実行すれば起動します。

#### コマンドラインでの実行

```terminal
$ flutter create myapp
$ cd myapp
$ flutter run -d windows
$ flutter run -d macos
$ flutter run -d linux
```

※ 他に認識されているデバイスがなければ、`-d <platform>` は省略可能です。

## リリース用のアプリをビルドする

```terminal
$ flutter build windows
$ flutter build macos
$ flutter build linux
```

各プラットフォームのストア（Microsoft Store / Mac App Store / Snapcraft 等）やインストーラー経由で本番配布が可能です。

## 既存のFlutterプロジェクトにデスクトップサポートを追加する

プロジェクトのルートディレクトリで、以下を実行します。

```terminal
$ flutter create --platforms=windows,macos,linux .
```

特定のプラットフォームだけ追加したい場合は、`--platforms` に必要な名前だけ指定してください。

## 補足: Flutter 3.50 での関連変更

- **Impeller**: Flutter 3.47 以降、macOS / Windows / Linux でもデフォルトのレンダラーになりました。
- **マルチウィンドウ API**: Flutter 3.50 では `RegularWindow` が `Window` にリネームされ、`WindowControllerLinux` が追加されています。
- **デザインライブラリ**: 新規プロジェクトのテンプレートは `package:material_ui/material_ui.dart`（`material_ui: ^1.14.0`）をデフォルトで import します（従来の `package:flutter/material.dart` は Flutter 3.50 で非推奨化）。
