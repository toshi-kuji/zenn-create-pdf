---
title: "Flutter Web (CanvasKit) で日本語や絵文字の描画問題を回避する"
emoji: "💩"
type: "tech"
topics: ["flutter"]
published: false
published_at: "2021-05-05 15:36"
# original_url: https://zenn.dev/inari_sushio/articles/ce9b3fb220fa15
# updated_at: 2021-08-31T18:58:42.224+09:00
# liked_count_snapshot: 28
# wayback_url: https://web.archive.org/web/20231129063435id_/https://zenn.dev/inari_sushio/articles/ce9b3fb220fa15
---

:::message
**2026年12月（Flutter 3.50 / Dart 3.14 時点）更新**

本記事は **2021年5月** に公開した記事を、**2026年12月（Flutter 3.50 / Dart 3.14 時点）** にアップデートしたものです（スクリーンショットや一部表現は公開当時のままです）。

- Flutter Web の **HTML レンダラー（`--web-renderer=html`）は廃止・削除済み** です。現在は CanvasKit および **WebAssembly（`flutter build web --wasm`）** が標準です（Chrome / Edge 137+ では Wasm がデフォルト、Flutter 3.50 では Safari 26.2+ / Firefox 147+ でもオプトイン利用可能）。
- Flutter 3.50 では CanvasKit 本体も軽量化（約 3.75 MB）され、フォントの自動フォールバックも改善されていますが、初回表示の Tofu 防止やデザイン統一のため、日本語フォント（Noto Sans JP 等）を明示的にバンドルするアプローチは引き続き有効です。
- サンプルコードは `package:material_ui/material_ui.dart`（`material_ui: ^1.14.0`） / Material 3 仕様（`ColorScheme.fromSeed` / `backgroundColor` / `foregroundColor`）に更新しています。
:::

# 問題

CanvasKit / Skwasm（Wasm）での描画は環境による描画差が少なく高速ですが、日本語などの 2 バイト文字や絵文字がフォント取得完了前に一時的にいわゆる "Tofu"（□）になってしまうことがあります。

https://github.com/flutter/flutter/issues/53897

https://github.com/flutter/flutter/issues/60037

（例）

![](/images/zprujo7iyyofmzprclc7rg7osmg9.png)

↓ 数秒後...

![](/images/v4l41iog4ytzd33cugy3l85mynp8.png)

現在の Flutter Web では HTML レンダラーによる回避は利用できないため、CanvasKit / Wasm 環境でも安定して日本語・絵文字を描画できる方法を紹介します。

# 回避方法

Tofu になってしまう文字が含まれるフォント（Web 配布ライセンスを満たす **Noto Sans JP** / **Noto Color Emoji** など）をプロジェクトに組み込んで、`MaterialApp` の `theme` で指定します。

:::message alert
- フォントを組み込む際、ファイル名が日本語の場合は半角英数字のファイル名に変更しておくのが安全です。
- macOS 同梱のヒラギノや Apple Color Emoji 等のフォントファイルをそのまま Web へ再配布するとライセンス上の問題になるため、本番アプリでは **Noto Sans JP** や **Noto Color Emoji** などの再配布可能なフォントを使用してください（ローカル検証時のみシステムフォントを使う場合は注意）。
:::

（例）`pubspec.yaml`

```yaml
flutter:
  fonts:
    - family: NotoSansJP
      fonts:
        - asset: fonts/NotoSansJP-Regular.ttf
    - family: NotoColorEmoji
      fonts:
        - asset: fonts/NotoColorEmoji.ttf
```

（例）日本語フォントを全体のテーマに指定（`package:material_ui/material_ui.dart` / Material 3）

```dart
import 'package:material_ui/material_ui.dart';

MaterialApp(
  theme: ThemeData(
    useMaterial3: true,
    fontFamily: 'NotoSansJP', // ←
    colorScheme: ColorScheme.fromSeed(
      seedColor: Colors.cyan,
      primary: Colors.cyan,
      secondary: Colors.yellow,
    ),
    elevatedButtonTheme: ElevatedButtonThemeData(
      style: ElevatedButton.styleFrom(
        backgroundColor: Colors.cyan[700],
        foregroundColor: Colors.white,
      ),
    ),
  ),
);
```

（例）絵文字フォントを個別指定

```dart
const Text(
  'あいうえお💩',
  style: TextStyle(
    fontFamilyFallback: ['NotoColorEmoji'], // ←
  ),
),
```

:::message alert
ここで `fontFamilyFallback` ではなく `fontFamily` を指定してしまうと、日本語部分が絵文字フォントで解決されず Tofu 化してしまうのでご注意ください。テーマ側で `fontFamilyFallback` を指定する方法もあります。
:::

# 結果

描画直後にきちんと表示されることがわかるように `Future.delayed()` で `Text` の読み込みを遅らせています（画像は公開当時の検証結果）。

![](/images/ecv63hjw6jilposofujauh2rti5m.gif)

*CanvasKitでの日本語と絵文字の描画*

`style` プロパティがある Widget であれば、`Text` だけでなく `TextField` などにも応用が可能です。
