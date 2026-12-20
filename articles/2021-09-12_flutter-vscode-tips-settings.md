---
title: "【Flutter】VSCodeでの開発が便利👍になる機能、設定まとめ"
emoji: "🥰"
type: "tech"
topics: ["flutter", "dart"]
published: false
published_at: "2021-09-12 14:58"
# original_url: https://zenn.dev/inari_sushio/articles/0f4c606c8340ee
# updated_at: 2022-06-04T18:43:45.419+09:00
# liked_count_snapshot: 161
# wayback_url: https://web.archive.org/web/20260511115409id_/https://zenn.dev/inari_sushio/articles/0f4c606c8340ee
---

:::message
**2026年12月（Flutter 3.50 / Dart 3.14 時点）更新**

本記事は **2021年9月** に公開した記事を、**2026年12月（Flutter 3.50 / Dart 3.14 時点）** にアップデートしたものです（スクリーンショットや一部表現は公開当時のままです）。

- サンプルコードの import を `package:material_ui/material_ui.dart`（`material_ui: ^1.14.0`）、コンストラクタを `super.key` に更新しています。
- Riverpod 向け `ConsumerWidget` スニペットは `flutter_riverpod: ^3.5.0`（3.x）に対応しています。
- `editor.codeActionsOnSave` の値は、近年の VS Code では boolean（`true`）ではなく `"explicit"` を指定します。
- `dart.useLsp` は現在デフォルトで常時有効のため設定不要です（`dart.renameFilesWithClasses` のみで動作します）。
- Flutter 3.47 以降、**Flutter Widget Previews** が Stable になっています。
:::

VSCodeでFlutterの開発をする際に時間節約になる公式機能や設定をまとめました（サードパーティの拡張以外です。またFlutterに特有のものでないものもあります）。

他におすすめがあればコメントで教えてください。

:::message
2022/7/4 追記

- [やまげん](https://zenn.dev/ymgn____)さんに、[「クラス名変更時にファイル名を自動で変える」](#%E3%82%AF%E3%83%A9%E3%82%B9%E5%90%8D%E5%A4%89%E6%9B%B4%E6%99%82%E3%81%AB%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E5%90%8D%E3%82%92%E8%87%AA%E5%8B%95%E3%81%A7%E5%A4%89%E3%81%88%E3%82%8B)の設定が Dart Code v3.28 から変更になっていた旨教えてもらいました。
:::

# ツリー構造のガイドを表示する

Android Studio/IntelliJ ではおなじみのエディタ上に表示されるガイドです。

コード構造を把握しやすくするための拡張は色々ありますが、この表示が個人的には一番わかりやすいです。

![](/images/d9985373e021b82b10ad3ca9.png)

*ツリー構造のガイド*

#### 設定方法

1. コマンドパレット（Ctrl/Cmd+Shift+P）から「Preferences: Open Settings (JSON)」を呼び出す
2. JSONに以下のエントリーを追加する

```jsonc
{
    "dart.previewFlutterUiGuides": true,
    // 以下はオプション
    "dart.previewFlutterUiGuidesCustomTracking": true,
    "dart.closingLabels": false
}
```

3. VSCodeを再起動する

#### [公式](https://dartcode.org/releases/v3-1/#preview-flutter-ui-guides)から補足

- 画像で線がダッシュになっている😭 のは、フォントサイズや行の高さなどによる影響みたいです。つながった線にするには **`editor.lineHeight`** を調整する必要があります。
- **`dart.previewFlutterUiGuidesCustomTracking`** も併せて `true` にすることで描画の遅延を防ぐことができます。
- この表示によってクロージングラベル（下記画像）が不要になる人もいるかと思います。クロージングラベルを非表示にするには **`dart.closingLabels`** を `false` にします。

![](/images/5e70e34164e4be7eaa158f07.png)

*クロージングラベル*

# カスタムのSnippetを追加する

自分の使い方や癖に合ったカスタムができるので、一度設定してしまえばかなりの時間節約になると思います。

![](/images/04576b85ac720d4d4564f162.gif)

*カスタムSnippet / ファイル名からクラスを自動生成*

#### 設定方法

1. コマンドパレット（Ctrl/Cmd+Shift+P）から「Preferences: Configure User Snippets」＞「dart.json (Dart)」を呼び出す
2. JSONに以下のフォーマットでエントリーを追加する

```jsonc
{
  "Snippetの名称": {
    "prefix": "トリガーキーワード",
    "body": [
      "実際のコード",
      "次の行はこのようにする"
    ],
    "description": "Snippetの説明"
  }
}
```

#### 補足

- エントリーの作成は [snippet generator](https://snippet-generator.app/) を使うと便利です。
- ファイル名などの変数を組み込むこともできます。詳しくは[こちら（公式）](https://code.visualstudio.com/docs/editor/userdefinedsnippets)

#### 個人的に使っているおすすめの設定

##### クラス名にファイル名を自動で反映

```jsonc
  "Named class": {
    "prefix": "Named class",
    "body": [
      "class ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/g} {",
      "  $1",
      "}"
    ],
    "description": "Named class"
  }
```

ファイル作成後、prefix の項目通り `named`〜 とエディタに入れれば Snippet が補完の一覧に出てくるので、選択して Tab か Enter。これでクラス名がファイル名そのままになります（大文字小文字、アンダーバーのありなしも自動調整）。

たとえば `todo_model.dart` というファイルだと `TodoModel` というクラスが作成できます。上記サンプルは何も継承しない素のクラス用ですが、`StatelessWidget` や Riverpod 3.x の `ConsumerWidget` 用の Snippet（Flutter 3.50 / `material_ui` / `super.key` 対応）も作ると便利です。

- `StatelessWidget` 用

```jsonc
  "Named StatelessWidget": {
    "prefix": "namedstless",
    "body": [
      "import 'package:material_ui/material_ui.dart';",
      "",
      "class ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/g} extends StatelessWidget {",
      "  const ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/g}({super.key});",
      "",
      "  @override",
      "  Widget build(BuildContext context) {",
      "    return const SizedBox($1);",
      "  }",
      "}"
    ],
    "description": "Named StatelessWidget (material_ui)"
  }
```

- `ConsumerWidget` 用（`flutter_riverpod: ^3.5.0`）

```jsonc
  "Named ConsumerWidget": {
    "prefix": "namedconsumer",
    "body": [
      "import 'package:flutter_riverpod/flutter_riverpod.dart';",
      "import 'package:material_ui/material_ui.dart';",
      "",
      "class ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/g} extends ConsumerWidget {",
      "  const ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/g}({super.key});",
      "",
      "  @override",
      "  Widget build(BuildContext context, WidgetRef ref) {",
      "    return const SizedBox($1);",
      "  }",
      "}"
    ],
    "description": "Named ConsumerWidget (material_ui)"
  }
```

# ファイル保存時の自動アクションを追加する

Ctrl/Cmd+S で保存したときに自動で行ってくれるアクションを追加することで時間節約になります。

#### 設定方法

1. コマンドパレット（Ctrl/Cmd+Shift+P）から「Preferences: Open Settings (JSON)」を呼び出す
2. JSONに以下のエントリーを追加する

```jsonc
{
    // ①コード整形の場合（Dart 3.7+ は新フォーマッタが標準）
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
        // ②コード修正の場合
        "source.fixAll": "explicit",
        // ③importの順番整理・未使用import削除の場合
        "source.organizeImports": "explicit"
    }
}
```

#### ②コード修正について

「[Fix All](https://dartcode.org/releases/v3-25/#fix-all-command)」コマンドです。

"PROBLEMS" として上がってくるもののうち、書いた本人が判断する必要性の薄いものが自動修正されます。また Flutter 3.50 での `material_ui` 移行のように、個別ルールを指定した一括修正（`dart fix --apply --code=migrate_design_widgets`）も CLI から実行できます。

たとえば、、

```dart
const duration = const Duration();
// ↓↓↓
const duration = Duration();

final text = "text";
// ↓↓↓
const text = "text";

final list = <int>[];
```

#### ③importの順番整理について

Effective Dartの[ベストプラクティス](https://dart.dev/guides/language/effective-dart/style#ordering)に沿った順番になります。未使用 import の自動削除もこちらの `"source.organizeImports"` で行われます。

たとえば、、

```dart
import 'package:my_app/todo_list.dart';
import 'dart:math';
import 'package:my_app/todo_model.dart';
import 'package:material_ui/material_ui.dart';

// ↓↓↓

import 'dart:math';

import 'package:material_ui/material_ui.dart';
import 'package:my_app/todo_list.dart';
import 'package:my_app/todo_model.dart';
```

# 括弧のペアを色分けする

VS Code 標準の高パフォーマンスな括弧色分け機能です（現在はデフォルトで有効になっています）。

```jsonc
{
    "editor.bracketPairColorization.enabled": true,
    "editor.guides.bracketPairs": true
}
```

![括弧の色分けと補助線追加](/images/435a05e9312e-20211122.png)

*括弧の色分けと補助線追加*

# 依存パッケージをコマンドパレットから追加する

「Dart: Add Dependency」と「Dart: Add Dev Dependency」コマンドです。

![依存パッケージの追加](/images/38578941710fde052ca1360e.gif)

*依存パッケージの追加*

# クラス名変更時にファイル名を自動で変える

クラス名を変更するとファイル名がそれに合わせる形で自動的に変更されます。また別ファイルの参照リンクも変更してくれます。（[参考](https://dartcode.org/releases/v3-27/#renaming-files-with-classes)）

条件は以下の通り。

- クラス名とファイル名が一致していること（大文字小文字、アンダースコアは無視される）
- Rename Symbol (F2) を使ってクラス名を変更すること
- 設定が以下の通りになっていること（LSP は現在デフォルトで常時有効なため `"dart.useLsp"` の指定は不要です）

```jsonc
{
    // always, prompt（選択制）, never のオプションあり
    "dart.renameFilesWithClasses": "always"
}
```

# 最後に

以上です。ハッピーFlutterライフを！
