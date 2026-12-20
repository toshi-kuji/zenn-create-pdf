---
title: "Dart 2.14 🎯 忙しい人のためのアップデートまとめ (21/9/9)"
emoji: "🎯"
type: "tech"
topics: ["flutter", "dart"]
published: true
# original_url: https://zenn.dev/inari_sushio/articles/6e8993cb466be7
# published_at: 2021-09-09T04:58:57.028+09:00
# updated_at: 2021-09-12T11:22:22.818+09:00
# liked_count_snapshot: 5
# wayback_url: https://web.archive.org/web/20260114101221id_/https://zenn.dev/inari_sushio/articles/6e8993cb466be7
---

:::message
**アーカイブ注記（2026年12月）**

本記事は **Dart 2.14（2021年9月）** 時点のリリースまとめとして当時の内容のまま保持しています。2026年12月時点の最新安定版は **Dart 3.14.4**（`dart migrate` や Wasm 安定化など）です。
:::

# はじめに

この記事は9月9日付の[Dart 2.14公式アナウンス](https://medium.com/dartlang/announcing-dart-2-14-b48b9bb2fb67)のまとめです。

Flutter 2.5 はこちら

https://zenn.dev/inari_sushio/articles/f55cebe855d919

# Dart ヤバイ

- RedMonkのプログラミング言語ランキングに初登場「驚くべき上昇」

  https://redmonk.com/sogrady/2021/08/05/language-rankings-6-21/
- Stack Overflowの最新調査で開発者に愛される言語7位

  https://insights.stackoverflow.com/survey/2021#technology-most-loved-dreaded-and-wanted

# Null safety 順調

- 上位250のパッケージはすべてnull safetyサポート
- 上位1000の94%がサポート
- flutter runの実行を解析すると56%のプロジェクトが移行済み

# Apple Silicon でのネイティブ実行サポート

- [SDK](https://dart.dev/get-dart)にmacOS ARM64版が追加
- Flutter SDKにバンドルされているDart SDKではまだ対応していない
- コマンドラインツールの実行速度がかなり速くなるはず

# Dart / Flutter の公式lintコレクション

- [スタイルルール](https://dart.dev/tools/linter-rules)が多いので、場面ごとにどのルールを適用するのがおすすめか公式見解を出そうという趣旨
- pedanticが使われてきたがこれはGoogle内部で使われてきたもので一般のスタイルガイドともFlutterチームのものとも少し異なるので、今後は以下の3つを使ってね
  - [package:lints/core.yaml](https://github.com/dart-lang/lints/blob/main/lib/core.yaml): Dartチームが考える理想のルール集。pub.devのスコアエンジンはpedanticの代わりにこれを基準にするように変更済み。
  - [package:lints/recommended.yaml](https://github.com/dart-lang/lints/blob/main/lib/recommended.yaml): マストのルール、プラスアルファ。一般的なDart開発に最適。
  - [package:flutter_lints/flutter.yaml](https://github.com/flutter/packages/blob/master/packages/flutter_lints/lib/flutter.yaml): マストのルールにFlutter特有のルールなどを追加。Flutterのコードにおすすめ。
    - Flutter 2.5 から flutter create 時に analysis_options.yaml が自動で生成され flutter_lints が dev_dependencies に追加されるようになります
- pedanticからの移行ガイドは[こちら](https://github.com/dart-lang/lints#migrating-from-packagepedantic)

# カスケード記法周りのフォーマッター改善

- カスケード記法を含む場合のコードのフォーマット速度を大幅改善
- 以下のケースでdoIt()がbadにかかるのかfooとbadにかかるのかわかりづらかった（実際は両者にかかる）のでフォーマットを変更

```dart:BEFORE
var result = errorState ? foo : bad..doIt();
```

```dart:AFTER
var result = errorState ? foo : bad
  ..doIt();
```

- その他の変更は[こちら](https://github.com/dart-lang/dart_style/pull/1033)

# 言語機能

- 右論理シフト演算子（[>>>](https://github.com/dart-lang/language/blob/master/accepted/future-releases/triple-shift-operator/feature-specification.md)）が復活（昔あったみたい）
- 型引数に関数型のジェネリクスが使えるようになった

```dart
late List<T Function<T>(T)> idFunctions;
```

- アノテーションに型引数が使えるようになった

```dart
@TypeHelper<int>(42, "The meaning")
```

# 公式パッケージ、コアライブラリ

- Objectクラスに静的メソッド [hash](https://api.dart.dev/stable/2.14.0/dart-core/Object/hash.html), [hashAll](https://api.dart.dev/stable/2.14.0/dart-core/Object/hashAll.html), [hashAllUnordered](https://api.dart.dev/stable/2.14.0/dart-core/Object/hashAllUnordered.html) が追加

:::message
備考：ハッシュコードのoverrideがこのようにできますね。

int get hashCode => Object.hash(todoText, todoDone);
:::

- DateTimeクラスで30分シフトのDST（daylight saving time）地域の時間処理が正確に
- package:ffi, アリーナアロケーターを利用したメモリ管理に対応
- package:ffigen, C typedefからDart typedef の生成が可能に

# pub.dev アップロード対象のコントロール

- pubコマンドで新しく .pubignore ファイルをサポート。pub.devにアップしたくないファイルやフォルダを指定できる。.gitignore と同じフォーマット。
- 詳細は[こちら](https://dart.dev/tools/pub/publishing#what-files-are-published)

# dart test 周りのパフォーマンス

- dart testに無関係なpubspecへの変更をした際にもネイティブへの事前コンパイルがなされていたのを、バージョンが変わった時だけbuildが走るように
- 事前コンパイル自体の速度も改善

# 破壊的変更

- [#46545](https://github.com/dart-lang/sdk/issues/46545): dart2js, デフォルト出力がES6に
- [#46100](https://github.com/dart-lang/sdk/issues/46100): スタンドアロンのdartツール stagehand, dartfmt, dart2native が非推奨（統合ツールへ移行）
- [#45451](https://github.com/dart-lang/sdk/issues/45451): Dart VMのネイティブ拡張が非推奨（Dart FFIへ移行）
