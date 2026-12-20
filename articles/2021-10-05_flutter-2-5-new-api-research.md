---
title: "Flutter 2.5リリース周りのAPIを研究してみる"
emoji: "🍗"
type: "tech"
topics: ["flutter", "dart"]
published: false
published_at: "2021-10-05 00:05"
# original_url: https://zenn.dev/inari_sushio/articles/a65da631a5c6da
# updated_at: 2021-10-05T17:23:29.954+09:00
# liked_count_snapshot: 13
# wayback_url: https://web.archive.org/web/20251114091711id_/https://zenn.dev/inari_sushio/articles/a65da631a5c6da
---

:::message
**2026年12月（Flutter 3.50 / Dart 3.14 時点）更新**

本記事は **2021年10月** に公開した記事を、**2026年12月（Flutter 3.50 / Dart 3.14 時点）** にアップデートしたものです（スクリーンショットや一部表現は公開当時のままです）。

公開当時は Flutter 2.5 時点の新 API を調査した記事ですが、その後の破壊的変更（`MaterialState` → `WidgetState`、`textTheme.headline5` → `headlineSmall`、`ThemeData.errorColor` → `colorScheme.error`、`package:flutter/material.dart` → `package:material_ui/material_ui.dart` / `material_ui: ^1.14.0`）に合わせてコード例を更新しています。
:::

![Dashatar生成画像](/images/107f227ae7bd52f0c8be8462.png)

*Dashatarで作成したDASHくん🍗  https://dashatar-dev.web.app/*

この記事ではFlutter 2.5リリースを振り返りつつ、新しく導入された、もしくは部分的・派生的アップデートのあったAPIを取り上げます。

📃 [実行可能なデモアプリを作ってみました（DartPad）](https://dartpad.dev/?null_safety=true&id=da6cfca6fb464f79c556cf424218fecb)

こちらのデモに沿ってポイントだけまとめていければと思います。

（コードを分割できないので見づらいです。あとChromeだと[フォーカスの挙動がたまにおかしい](https://github.yuuza.net/dart-lang/dart-pad/issues/2011)ようなのでChrome以外推奨です！）

# 【画面1】FloatingActionButton

![FloatingActionButton](/images/b81a977c3f1e94a73b775196.png)

Flutter 2.5から .small と .large のコンストラクタが増えました。またそれに伴って[FloatingActionButtonThemeData](https://api.flutter.dev/flutter/material/FloatingActionButtonThemeData-class.html)にいくつかプロパティが追加されているようです。

```dart
              FloatingActionButton.large(
                onPressed: () {},
                child: const Icon(Icons.download),
              ),
```

```dart
    return MaterialApp(
      theme: ThemeData(
        floatingActionButtonTheme: const FloatingActionButtonThemeData(
          extendedIconLabelSpacing: 10,
          extendedTextStyle: TextStyle(fontSize: 21),
          extendedSizeConstraints: BoxConstraints.tightFor(height: 90),
        ),
```

# 【画面2】WidgetState.scrolledUnder（旧 MaterialState.scrolledUnder）

![scrolledUnder](/images/78f659363b7730b4d07c1e6f.gif)

Flutter 2.5 で `MaterialState.scrolledUnder` として追加され、Flutter 3.22 以降で汎用の **`WidgetState.scrolledUnder`** へ移行しました。

> Used by AppBar to indicate that the primary scrollable's content has scrolled up and behind the app bar.

とある通り、AppBar に隣接する Scrollable なウィジェットがスクロールして AppBar の下に隠れた状態のことを指しています。また `AppBar` / `SliverAppBar` で使用することが前提になっているようです。

```dart
      child: Scaffold(
        appBar: AppBar(
          backgroundColor: WidgetStateColor.resolveWith((states) {
            return states.contains(WidgetState.scrolledUnder)
                ? Colors.red
                : Theme.of(context).colorScheme.primary;
          }),
        ),
```

# 【画面3】ScrollMetricsNotification

![ScrollMetricsNotification](/images/573cf883b744535c5bf1b4e3.gif)

Notification系のクラスに[ScrollMetricsNotification](https://api.flutter.dev/flutter/widgets/ScrollMetricsNotification-class.html)が加わりました。[ScrollNotification](https://api.flutter.dev/flutter/widgets/ScrollNotification-class.html)との違いは、前者がユーザーがスクロール動作を行うごとに関連指標を通知してくれるのに対して、後者はユーザーのスクロール動作以外（リストアイテムの追加、ウィンドウサイズの変更等）のそれを通知してくれます。

デモでは試しに、ボタンを押すたびにFlutterLogoがリストに追加され、スクロール可能な領域（maxScrollExtent）が増えるたびに通知を受け取るWidgetを作ってみました。

通知を受け取るとAppBarにmaxScrollExtentの値が表示されます。

```dart
class _ScrollMetricsPageState extends State<ScrollMetricsPage> {
  int _itemCount = 4;
  double _scrollExtent = 0.0;
  String get _title => _scrollExtent == 0.0
      ? 'ScrollMetricsNotification'
      : 'maxScrollExtent: ${_scrollExtent.round()}';
  // 中略
      child: Scaffold(
        appBar: AppBar(
          title: Text(_title),
        ),
        // ScrollNotificationだとアイテム追加しても更新されない
        body: NotificationListener<ScrollMetricsNotification>(
          onNotification: (notification) {
            setState(() {
              _scrollExtent = notification.metrics.maxScrollExtent;
            });
            return false;
          },
          child: SingleChildScrollView(
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.stretch,
              children: [
                for (var i = 0; i < _itemCount; i++)
                  const FlutterLogo(size: 120),
              ],
            ),
          ),
        ),
        floatingActionButton: FloatingActionButton(
          child: const Icon(Icons.add),
          onPressed: () => setState(() => _itemCount++),
        ),
      ),
```

# 【画面4】showMaterialBanner

[MaterialBanner](https://api.flutter.dev/flutter/material/MaterialBanner-class.html)の関連メソッド（[showMaterialBanner](https://api.flutter.dev/flutter/material/ScaffoldMessengerState/showMaterialBanner.html)ほか）がScaffoldMessengerStateに追加されました。

![showMaterialBanner](/images/9244030349ba428adf95b7a0.png)

同じようなメソッドに以前からshowSnackBarがありますが、Materialにおける[Banner](https://material.io/components/banners)と

[SnackBar](https://material.io/components/snackbars)の違いは以下の通りだそうです。

| コンポーネント | 優先度 | ユーザーアクション |
| --- | --- | --- |
| Snackbar | 低い | 任意。Snackbarは自動で消える |
| **Banner** | **高い〜中** | **任意。Bannerはユーザー自身の意図で消すか、原因解決によって消す** |
| *[Material公式](https://material.io/components/banners#usage)より引用* |  |  |

デモではこんなふうに実装してみました。

```diff dart
  Widget build(BuildContext context) {
    final banner = MaterialBanner(
      padding: const EdgeInsets.all(30),
      backgroundColor: Theme.of(context).colorScheme.surfaceContainerHighest,
      contentTextStyle: Theme.of(context).textTheme.headlineSmall,
      leading: Icon(Icons.info, color: Theme.of(context).colorScheme.error),
      content: const Text('This is the new MaterialBanner.'),
      actions: [
        TextButton(
+         onPressed: ScaffoldMessenger.of(context).hideCurrentMaterialBanner,
          child: const Text('Hide'),
        ),
      ],
    );

    return OutlinedButton.icon(
      onPressed: () {
        // showだけの場合はバナーが表示のキューに追加される
        // これは試しにやってみただけで好ましくない例と思われる
        ScaffoldMessenger.of(context)
+         ..removeCurrentMaterialBanner()
+         ..showMaterialBanner(banner);
      },
      icon: const Icon(Icons.chat),
      label: const Text('Show MaterialBanner'),
      style: const ButtonStyle(splashFactory: InkSplash.splashFactory),
    );
  }
```

*Materila公式に「Bannerはユーザー自身の意図で消すか、原因解決によって消す」とある通り、showMaterialBannerの前にremoveCurrentMaterialBannerは非推奨だと思われます。*

##### 消す系のメソッド三兄弟の違い

- [hideCurrentMaterialBanner](https://api.flutter.dev/flutter/material/ScaffoldMessengerState/hideCurrentMaterialBanner.html)
- [removeCurrentMaterialBanner](https://api.flutter.dev/flutter/material/ScaffoldMessengerState/removeCurrentMaterialBanner.html)
- [clearMaterialBanners](https://api.flutter.dev/flutter/material/ScaffoldMessengerState/clearMaterialBanners.html)

  バナーを消すためのメソッドが3つあって少しややこしかったので、違いをまとめてみました。

|  | hideCurrent | removeCurrent | clearMaterialBanners |
| --- | --- | --- | --- |
| 対象 | 表示中のバナー | 表示中のバナー | **表示キュー内の全バナー** |
| 動作 | 消す | 消す | 消す |
| アニメーション | あり | **なし** | あり |

# 【画面5】テキスト編集時のキー動作のoverride

![テキスト編集時のキー動作変更](/images/90976a86f2f93a6cc3ffb664.gif)

テキスト編集時のキー動作が変更できるようになりました。テキスト編集周りの仕組みを改修してFlutterの柔軟性を上げるという計画の一環？のようです。

**【参考】**

https://docs.google.com/document/d/1QaVIr1bbOWJGNyyNsB75sXgTDRMuxP268sLGTBNDut0/

https://flutter.dev/docs/development/ui/advanced/actions_and_shortcuts

[#85381](https://github.com/flutter/flutter/pull/85381)、[#78522](https://github.com/flutter/flutter/pull/78522)、[#75004](https://github.com/flutter/flutter/issues/75004) ほか

---

デフォルトのキー動作と各プラットフォームで決められたショートカット（[DefaultTextEditingShortcuts](https://api.flutter.dev/flutter/widgets/DefaultTextEditingShortcuts-class.html)、[DefaultTextEditingActions](https://api.flutter.dev/flutter/widgets/DefaultTextEditingActions-class.html)）をoverrideするには、ウィジットツリーのどこかに以下のいずれかのウィジットを挟みます。

- [Shorcuts](https://api.flutter.dev/flutter/widgets/Shortcuts-class.html)、[Actions](https://api.flutter.dev/flutter/widgets/Actions-class.html)の組み合わせ
- [FocusableActionDetector](https://api.flutter.dev/flutter/widgets/FocusableActionDetector-class.html)（ShortcutsとActionsとMouseRegionとFocusを混ぜたようなWidget）

（※ Flutter 2.5で導入されたAPIというわけではないです。）

これらをたとえば、TextFieldを挟む形で使えばそのTextFieldにフォーカスが合ったときに設定内容が有効になり、MaterialAppなどの直下で使えばアプリ全体のFocusツリーで有効になります。

:::message
逆に一切使わない場合はMaterialAppの actions/shortcutsプロパティ の設定通りとなります。プロパティがnull（指定なし）の場合は WidgetsApp/MaterialApp/CupertinoApp によりウィジットツリーに挿入される DefaultTextEditingShortcuts DefaultTextEditingActions の設定が適用されます。
:::

今回は **FocusableActionDetector** を使ってみました。

```dart
    // Focusableな Shortcuts + Actions + MouseRegion ウィジット
    return FocusableActionDetector(
      shortcuts: shortcuts,
      actions: actions,
      autofocus: true,
      focusNode: _focusNode,
      child: Scaffold(
```

shortcutsプロパティには[「Shorcutsウィジット」のshortcutsプロパティ](https://api.flutter.dev/flutter/widgets/Shortcuts/shortcuts.html)と同じものを指定します。

```dart
    const shortcuts = <ShortcutActivator, Intent>{
      SingleActivator(LogicalKeyboardKey.arrowRight): ToAdjacentIntent(next: true),
      SingleActivator(LogicalKeyboardKey.arrowLeft): ToAdjacentIntent(next: false),
      SingleActivator(LogicalKeyboardKey.keyV, meta: true): ToEdgeIntent(toStart: false),
      SingleActivator(LogicalKeyboardKey.keyC, meta: true): ToEdgeIntent(toStart: true),
    };
```

shortcutsは**ShortcutActivator**をキー、**Intent**を値とするMapです。

ShortcutActivatorはキーの操作そのものを指し、これにより[Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html)（ユーザーの意図）をFlutterに伝えることができます。

ShortcutActivatorには以下の3つがあります。

- CharacterActivator ... 特定の文字を表すときに使う
- LogicalKeySet ... 主にキーの組み合わせを表すときに使う
- SingleActivator ... 矢印や単独キーとcmd/opt/shift/ctrlの組み合わせを表すときに使う

Intentは抽象クラスなので、FlutterのAPIですでに用意されている〜Intent系のクラスを使うかIntentを継承したクラスを作成します。

```dart
// 隣のページに移動したいIntent
class ToAdjacentIntent extends Intent {
  final bool next;
  const ToAdjacentIntent({required this.next});
}
// PageViewの端に移動したいIntent
class ToEdgeIntent extends Intent {
  final bool toStart;
  const ToEdgeIntent({required this.toStart});
}
```

そしてactionsプロパティにも[「Actionsウィジット」のactionsプロパティ](https://api.flutter.dev/flutter/widgets/Actions/actions.html)に相当するものが入ります。

```dart
    final actions = <Type, Action>{
      ToAdjacentIntent: CallbackAction<ToAdjacentIntent>(
        onInvoke: (intent) => _toAdjacent(next: intent.next),
      ),
      ToEdgeIntent: CallbackAction<ToEdgeIntent>(
        onInvoke: (intent) => _toEdge(toStart: intent.toStart),
      ),
    };
```

「Intentの型」をキー、[Action](https://api.flutter.dev/flutter/widgets/Action-class.html)を値とするMapです。キー操作に応じてコールバックを呼び出したい場合は [CallbackAction](https://api.flutter.dev/flutter/widgets/CallbackAction-class.html) を使います。

shorcutsでFlutterに伝えたIntent（ユーザーの意図）を汲んで、actionsで実際の動作を実行するという流れになっています。

ActionとIntentが分かれていたりなど一見面倒に思えますが、なぜそのような実装になっているかについては最近公式に追加されたこちらの記事に詳細が書いてあります。

https://flutter.dev/docs/development/ui/advanced/actions_and_shortcuts

デモアプリでは **Cmd + C** を画面左端への移動、**Cmd + V** を画面右端への移動にoverrideしています。TextFieldだけでなく全体で有効です。

# 【画面6】Androidフルスクリーンモード

![immersiveSticky](/images/1c00442f0f917ef6db38b709.gif)

*SystemUiMode.immersiveSticky*

Androidの各種全画面モードに細かく対応した[アップデート群](https://github.com/flutter/flutter/pull/81303)です。

（全画面モードの違いについてはこちらがわかりやすいです）

https://developer.android.com/training/system-ui/immersive?hl=ja

- 観賞モード（Lean back）
- 没入モード（Immersive）
- アプリ優先型没入モード（Sticky immersive）

※ これ以外の通常モード（ステータスバーとナビゲーションバーが固定された状態）がEdge To Edge

最近追加されたっぽいこちらの2つのメソッドだけ使ってみました。

##### SystemChrome.[setEnabledSystemUIMode](https://api.flutter.dev/flutter/services/SystemChrome/setEnabledSystemUIMode.html)

UIのモード（[SystemUiMode](https://api.flutter.dev/flutter/services/SystemUiMode-class.html)）を設定することができます。

deprecatedになったsetEnabledSystemUIOverlaysの代わりに使うもののようです。

```dart
            SystemChrome.setEnabledSystemUIMode(
              SystemUiMode.immersiveSticky,
            );
```

##### SystemChrome.[setSystemUIChangeCallback](https://api.flutter.dev/flutter/services/SystemChrome/setSystemUIChangeCallback.html)

フルスクリーンモードにおいて、ユーザー動作などによりオーバーレイの状態に変化があったときに呼び出されるコールバックを設定することができます。

```dart
void main() {
  WidgetsFlutterBinding.ensureInitialized();
  SystemChrome.setSystemUIChangeCallback((systemOverlaysAreVisible) async {
    print(systemOverlaysAreVisible);
  });
  runApp(const MyApp());
}
```

# 最後に

ということで2.5というよりは、ほとんどキーボードショートカットの記事になってしまいました。これについてはいずれ別の機会に研究してみたいと思います。
