---
title: "【Flutter】キー入力イベント処理の周辺知識とWidget選定"
emoji: "🎹"
type: "tech"
topics: ["flutter", "dart"]
published: false
published_at: "2021-12-09 12:22"
# original_url: https://zenn.dev/inari_sushio/articles/746ad8a0470594
# updated_at: 2021-12-09T12:52:17.819+09:00
# liked_count_snapshot: 38
# wayback_url: https://web.archive.org/web/20251210120604id_/https://zenn.dev/inari_sushio/articles/746ad8a0470594
---

:::message
**2026年12月（Flutter 3.50 / Dart 3.14 時点）更新**

本記事は **2021年12月** に公開した記事を、**2026年12月（Flutter 3.50 / Dart 3.14 時点）** にアップデートしたものです（スクリーンショットや一部表現は公開当時のままです）。

公開当時は移行期だった `RawKeyboard` / `RawKeyEvent` / `RawKeyboardListener` / `Focus.onKey` は正式に **deprecated** となり、現在は **`HardwareKeyboard` / `KeyEvent` / `KeyboardListener` / `Focus.onKeyEvent`** の系統へ完全移行しています（Flutter 3.19 以降、`ShortcutActivator` 等も `KeyEvent` ベースに統一済み）。
:::

🎄 この記事は2021年 [Flutterアドベントカレンダー](https://qiita.com/advent-calendar/2021/flutter) 12月8日分の記事です 🎅

![Photo by Wilhelm Gunkel on Unsplash](/images/17e0655c002a-20211208.png)

*Photo by [Wilhelm Gunkel](https://unsplash.com/@wilhelmgunkel?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText) on Unsplash*

# 概要

Flutterにはキーボード入力イベントを処理するAPIが複数混在しています。Widget系だけでも `KeyboardListener` `EditableText` `Shorcuts/Actions` `FocusableActionDetector` などがあり、周辺APIの整理・更新も活発に行われているようです。

このような状況のためか、キー入力処理周りの知見をネット上で探そうにも情報自体が少なく、全体像をつかむのに苦労します（そもそもFlutterの利用がタッチデバイス向けアプリ中心という事情もあるかと思います）。

という個人的体験から、キー入力イベント周りの知識、とりわけ関連ウィジェットの使い分けに関して本記事でまとめてみることにしました。

:::message
内容に関してお気づきの点があればコメント欄にて指摘いただけると助かります。
:::

# 周辺知識まとめ

本題に入る前に前提となる知識を軽くおさらいします。

### ◆キー入力イベントを処理するAPIの系統

Flutter のキー入力 API には歴史的に以下の 2 系統が存在していましたが、現在は **2. の `HardwareKeyboard` + `KeyEvent` 系統のみを使用** します。

1. ~~`RawKeyboard` + `RawKeyEvent` 系統~~（**deprecated**）
2. [`HardwareKeyboard`](https://api.flutter.dev/flutter/services/HardwareKeyboard-class.html) + [`KeyEvent`](https://api.flutter.dev/flutter/services/KeyEvent-class.html) 系統（**現行標準**）

たとえば、`Focus` ウィジェットの旧 `onKey`（`RawKeyEvent`）は非推奨となり **`onKeyEvent`（`KeyEvent`）** を使います。ウィジェットも `RawKeyboardListener` ではなく **`KeyboardListener`** を使用します。

https://docs.flutter.dev/release/breaking-changes/key-event-migration

https://api.flutter.dev/flutter/services/HardwareKeyboard-class.html

※ 移行ガイドや `RawKeyboard` 系統との相違点については上記リンク先に詳細が書かれています。

### ◆キー入力イベントの種類

そもそもFlutterにおける「**キー入力イベント**」とは。

「キー入力イベント」を表す抽象クラスに [KeyEvent](https://api.flutter.dev/flutter/services/KeyEvent-class.html) （新系統）があります。それによると以下の3つがイベントのベースとなるとのこと。

1. `KeyDownEvent` - ユーザーが●●のキーを押した
2. `KeyRepeatEvent` - ユーザーが●●のキーを押しっぱなしにしている
3. `KeyUpEvent` - ユーザーが●●のキーを解放した

このイベント情報は、[KeyEventManager](https://api.flutter.dev/flutter/services/KeyEventManager-class.html)がプラットフォーム側から受け取ったキー入力情報が元になっています。そこから情報の加工が進み、Flutterのより高レベルのAPIで「修飾キー（ctrl/opt/cmd/shiftなど）との組み合わせ」や「同時入力」が判定されるなどして情報がアプリで利用されていきます。

### ◆キー入力情報の用途

ユーザーによるキー入力をアプリで利用する用途としては、概ね以下の3つになるかと思います。

1. **テキスト入力**（イベントを文字情報として出力）
2. **アプリの機能を呼び出すショートカット**（細かい検知は不要、修飾キーとの組み合わせもあり）
3. **ゲーム等における繊細もしくは複雑な操作**（細かいキーの押し上げ、特別な組み合わせなどの検知）

ただ、これらの境界は曖昧なところもあります。ゲームによっては 2. でも十分な場合もあるかと思うので参考程度です。

### ◆「キー」の種類

キーボードの「キー」を表すクラスには[LogicalKeyboardKey](https://api.flutter.dev/flutter/services/LogicalKeyboardKey-class.html)と[PhysicalKeyboardKey](https://api.flutter.dev/flutter/services/PhysicalKeyboardKey-class.html)の2種類があります。

`LogicalKeyboardKey`が押されたキーの結果を表すのに対し、`PhysicalKeyboardKey`はQWERTYキーボードにおけるキーを表します。

たとえば、フランスで使われるキーボードには[AZERTY配列](https://info.ensemblefr.com/daisuke-114.html)のものもあり、QWERTYに対して「Q」と「A」の位置が逆になっています。

このようなケースでは、「capslockキーの右隣にあるキー（**QWERTY配列ではA**だけどAZERTY配列ではQ）でゲームキャラクターを左に移動させたい」という場合に`LogicalKeyboardKey.keyA`で移動の判別をしてしまうと、**Qを押すことになる**AZERTY配列のキーボードでは対応できません。

なのでこのような場合は`PhysicalKeyboardKey.keyA`を指定する必要があります。

### ◆キー入力とフォーカス（Focus）の関係

Flutterにおいて、あるウィジェットが「フォーカス状態にある」とは「**キー入力を受け付けられる状態にある**」という意味合いになります。

たとえば、enterキーを`TextField`ウィジェットにフォーカスして入力したのか、`ElevatedButton`だったのかでは同じキー入力イベントでも結果が異なってしまいます。

そのためキー入力情報を処理するということは同時に、**フォーカスをコントロールする**ということでもあり、この2つは切っても切れない関係にあります。このことは[Focus](https://api.flutter.dev/flutter/widgets/Focus-class.html)ウィジェットが`onKeyEvent`プロパティを持つことからもわかります。

タッチデバイス向けのアプリにおいてはあまり意識することはないですが、ユーザーからのキー入力情報を利用するアプリにおいてフォーカスは重要な要素です。

フォーカスを理解するにはこのリンク先の内容が一番だと思います。

https://docs.flutter.dev/development/ui/advanced/focus

中でも、用語解説のパートが理解に**とても**役立ちました。以下、その意訳です。

1. **Focus tree** - ウィジェットツリーのうち、ボタンなどフォーカス可能なウィジェットだけを抜き出したツリー。
2. **Focus node** - フォーカスツリーを構成するもの。フォーカスノードは 4. のフォーカスチェーンの中にあるとき、「フォーカスを持っている状態」であると言えることができる。そしてこの状態のときに限ってキー入力イベントを受け付けることができる。
3. **Primary focus** - フォーカスを持っているノードのうち、フォカスツリーの一番末節にあるノードのフォーカスのこと。この末節から根っこに向かって（フォーカスチェーンに沿って）親ノードにキー入力イベントが伝わっていく。
4. **Focus chain** - フォーカスツリーの「フォーカスを持つ末節（プライマリーフォーカス）」から根っこのノードにかけてのノード群。
5. **Focus scope** - フォーカスノードのうち、他のノードを束ねてグループを作り、そのグループのみがフォーカスを持つことを許すことができる特別なノード（元締め的な）。グループのうちどのノードが直前にフォーカスを持っていたかを記憶している（「現フォーカスを持つノード」を含むウィジェットがツリーから削除された場合に、直前のノードにフォーカスを持たせられる）。
6. **Focus traversal** - フォーカス可能なノード群の中でフォーカスが移動する順番のこと（[FocusTraversalPolicy](https://api.flutter.dev/flutter/widgets/FocusTraversalPolicy-class.html)によって決まる）。tabキーを押してフォーカスを移動するのが一般的。

また、すべてのウィジェットがフォーカスを持てる（フォーカスノードを保持する）わけではなく、テキストフィールド系やボタン系のウィジェットなどあらかじめフレームワーク側で決められていますが、フォーカスノードを持てないウィジェットを`Focus`ウィジェットなどでラップすることで擬似的に持たせることができます。

# キー入力イベントを処理するウィジェットたち

この記事の本題？です。

前述の用途に沿って、使うべきウィジェットを挙げるとしたら以下のようになるかと思います。

1. **テキスト入力**（イベントを文字情報として出力）

   👉 `EditableText` / `TextField` / `TextFormField` / `CupertinoTextField`

💬 これは当たり前ですね。。唯一ソフトウェアキーボードにも対応。

---

2. **アプリの機能を呼び出すショートカット**（細かい検知は不要、修飾キーとの組み合わせもあり）

   👉 `Shortcuts` + `Actions` + フォーカス可能なウィジェット / `FocusableActionDetector`

💬 詳細は以前書いた[こちらの記事](https://zenn.dev/inari_sushio/articles/a65da631a5c6da#%E3%80%90%E7%94%BB%E9%9D%A25%E3%80%91%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88%E7%B7%A8%E9%9B%86%E6%99%82%E3%81%AE%E3%82%AD%E3%83%BC%E5%8B%95%E4%BD%9C%E3%81%AEoverride)を読んでください。細かい上げ下げには対応できませんが、単独キー・修飾キーを含むキーの組み合わせに対応できます。

---

3. **ゲーム等における繊細もしくは複雑な操作**（細かいキーの押し上げ、特別な組み合わせなどの検知）

   👉 `KeyboardListener` / `Focus` /（ウィジェットじゃないけど）`HardwareKeyboard.instance`

💬 2.を兼ねることもできますが、個人的にはこの用途に使うのがいいのかなと思います。キーを押したか・上げたか・押しっぱなしにしたかによって処理を変えられるため、たとえばタイピングゲームとか、バーチャルピアノとかでしょうか。

ちなみに`KeyboardListener`は`Focus`の**ラッパーウィジェット**です。

# 最後に

続編の記事でデモアプリを作りながら`FocusableActionDetector`や`KeyboardListener`の具体的な使い方を紹介する予定です。

最後まで読んでいただきありがとうございました。
