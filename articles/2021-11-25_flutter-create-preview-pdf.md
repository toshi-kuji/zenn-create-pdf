---
title: "FlutterでPDFを作成、保存、プレビューする"
emoji: "📕"
type: "tech"
topics: ["flutter", "dart"]
published: false
published_at: "2021-11-25 15:45"
# original_url: https://zenn.dev/inari_sushio/articles/3336ac12141840
# updated_at: 2021-11-25T16:13:46.422+09:00
# liked_count_snapshot: 52
# wayback_url: https://web.archive.org/web/20250815205838id_/https://zenn.dev/inari_sushio/articles/3336ac12141840
---

:::message
**2026年12月（Flutter 3.50 / Dart 3.14 時点）更新**

本記事は **2021年11月** に公開した記事を、**2026年12月（Flutter 3.50 / Dart 3.14 時点）** にアップデートしたものです（スクリーンショットや一部表現は公開当時のままです）。

- 使用パッケージを最新版（`pdf: ^3.14.0` / `printing: ^6.0.0` / `material_ui: ^1.14.0`）および `super.key` 構文に更新しています。
- **`printing` 6.0.0** は公式で `flutter/material.dart` から **`material_ui`（`^1.13.0` 以降）へ移行済み** です（最小要件: Flutter `>=3.47.0` / Dart `>=3.13.0`、依存: `pdf: ^3.13.0`、`web: ^1.0.0`）。そのため `MaterialUiCompatibilityBridge` を挟まず `package:material_ui/material_ui.dart` とそのまま併用できます。
- Web で独自にダウンロード処理を実装する場合、Flutter 3.50 では `dart:html` が正式に非推奨化されているため、`package:web`（`^1.1.2`）+ `dart:js_interop` を使用してください。
- macOS では `macos/Runner/*.entitlements` に `com.apple.security.print` が必要です。iOS の依存解決は Swift Package Manager に対応済みです（`printing` 5.15.0 以降）。
- `pdf` **3.14.0** では `PdfColor` アルファの装飾/枠線反映、CMYK 変換修正、ToUnicode CMap 準拠修正、高速化等が入っています（`Document` / `Page` / `MultiPage` の基本 API は互換）。
:::

![PDFを作成、保存、プレビューする](/images/53608b84e010-20211124.png)

# はじめに

FlutterでPDFを作成、保存、プレビューできる機能を搭載したアプリの制作を検討しており、PDF回りのライブラリの調査をしていました。色々と試した結果、私の用途では以下2つのライブラリを使用するのがベターという結論になったのでコードや所見など共有できればと思います。

1. **pdf**

   PDFデータを「作成」するためのライブラリです。若干癖がありラーニングカーブがそこそこある気がしますが、PDFのコンテンツを`material_ui`ライブラリのウィジェットを組む感覚で作成できるためアウトプットが想像しやすく、使い心地がいいです。

https://pub.dev/packages/pdf

2. **printing**

   PDF含むドキュメントデータをプレビュー、印刷、共有等するためのライブラリです。PDFをプレビューするライブラリは他にもありますが、**1. と同じ作者**で相性もいいため、今回セットで使ってみることにしました。

https://pub.dev/packages/printing

これらをいじりながら作成したデモアプリがあるので、それに沿って解説させていただきます。

（参考ソースコード）

https://github.com/toshi-kuji/zenn-articles/tree/main/zenn-create-pdf

![サンプル動作イメージ](/images/b86a531f0e6e-20211124.gif)

*サンプル動作イメージ*

（主に使用したライブラリ）

- `pdf`: ^3.14.0
- `printing`: ^6.0.0
- `material_ui`: ^1.14.0
- （Web 独自保存処理を使う場合）`web`: ^1.1.2

```terminal
flutter pub add pdf printing material_ui
```

# PDFデータを作成する

### Documentオブジェクトの設定

「pdfライブラリ」では一つのPDFドキュメントのオブジェクトを [Document](https://pub.dev/documentation/pdf/latest/widgets/Document-class.html) というクラスで表しています。

そのDocumentが持つ[save](https://pub.dev/documentation/pdf/latest/widgets/Document/save.html)メソッドを実行することでPDFのデータ（[Uint8List](https://api.dart.dev/dart-typed_data/Uint8List-class.html)）を生成することができ、Fileクラスなどに渡して「保存」が可能になります。

なので何はともあれ、まずはその`Document`を作成して返してくれるファンクションを作るところから始めましょう。

```dart:services > pdf_creator.dart など
import 'package:pdf/widgets.dart';

class PdfCreator {
  static Future<Document> create() async {
    final pdf = Document(author: 'Me');
    // ページの作成
    // ページをDocumentに追加
    return pdf;
}
```

ファンクションの流れとしては、このDocumentに、[addPage](https://pub.dev/documentation/pdf/latest/widgets/Document/addPage.html)メソッドで「ページ」を追加していく形になります。

Documentのプロパティには様々な設定要素があり、圧縮の設定や[メタデータ](https://pub.dev/documentation/pdf/latest/pdf/PdfInfo-class.html)などの情報を付与できますが、ここでは`author`（作者）情報を追加するだけに留めています。

### Pageオブジェクトの設定

次に、表紙となるページを作成してみましょう。単体のページを作成するには[Pageクラス](https://pub.dev/documentation/pdf/latest/widgets/Page-class.html)を使用します。

```dart:services > pdf_creator.dart
    final cover = Page(
      pageTheme: PageTheme(), // テーマを設定
      build: (context) {
        // PDFコンテンツの本体部分であるWidgetを返す
      }
    );
```

`Page`クラスで鍵となるプロパティは`pageTheme`と`build`のみです。それ以外のプロパティは結局すべて`PageTheme`の設定要素となるため、とりあえず無視して良いかと思います（pageThemeと「build以外の他のプロパティ」を同時に設定すると *開発時AssertionError* が出ます）。

まずはpageThemeから設定してみたいと思います。

:::message alert
- このpdfライブラリを使う上で一つ注意が必要なのが、 **pdf/widgets の多くのクラス名が `material_ui` のものと被る**という点です。通常のFlutterのUIを組むようにPDFのコンテンツを作成できるように同じクラス名を採用しているものと思われます。
- そのため pdf/widgets パッケージを使用する際は**別ファイルを立ててそこで `material_ui` をインポートせずに使用する**か、`import 'package:pdf/widgets.dart' as pdf` などとして「pdf.Text()」 のように**プリフィックス付きで使用する**ことをおすすめします。
:::

```diff dart:services > pdf_creator.dart
import 'package:pdf/pdf.dart';
import 'package:pdf/widgets.dart';
 // 省略
    final cover = Page(
+     pageTheme: PageTheme(
+       theme: ThemeData.withFont(base: font),
+       pageFormat: PdfPageFormat.a4,
+       orientation: PageOrientation.portrait,
+       buildBackground: (context) => Opacity(
+         opacity: 0.3,
+         child: FlutterLogo(),
+       ),
+     ), 
      build: (context) {
        // PDFコンテンツの本体部分であるWidgetを返す
      }
    );
```

[PageThemeクラス](https://pub.dev/documentation/pdf/latest/widgets/PageTheme-class.html)ではページサイズ（フォーマット）や向き（オリエンテーション）、背景、テキストテーマなどが設定できます。

ここではA4サイズ・縦向き、背景に （pdf/widgetsの）`Opacity > FlutterLogo`を設定しています。

`PageTheme.theme`に設定した（pdf/widgetsの）[ThemeData](https://pub.dev/documentation/pdf/latest/widgets/ThemeData-class.html)はMaterialのそれと異なり、主にテキストスタイルのテーマを表したものです。

`Page.theme` `PageTheme.theme`ともに指定がない場合はデフォルトのスタイルが適用されますが、日本語をPDFにする場合は**フォントの埋め込みが実質必須**なので、ここで指定しておきます。

### フォントの読み込みと設定

[ThemeData.withFont](https://pub.dev/documentation/pdf/latest/widgets/ThemeData/ThemeData.withFont.html)は`ThemeData`のすべてのテキストスタイルに一括でフォントを適用することができるfactoryコンストラクタです。`base`の他に`bold`パラメータなどがあり、スタイル別にフォントを分けることも可能です。

フォントはThemeDataの設定の前に、[rootBundle](https://api.flutter.dev/flutter/services/rootBundle.html)を使用してassetsフォルダから読み込んでおきます。（pubspec.yamlでのaasetsフォルダ登録を忘れずに！）

このデモではフォントにGoogleフォントの[ShipporiMincho](https://fonts.google.com/specimen/Shippori+Mincho)を使用しました。

```diff dart:services > pdf_creator.dart
class PdfCreator {
  static Future<Document> create() async {
    // フォントの読み込みとオブジェクト化
+   final fontData = await rootBundle.load('assets/ShipporiMincho-Regular.ttf');
+   final font = Font.ttf(fontData);

    final pdf = Document(author: 'Me');

    // 表紙の作成
    final cover = Page(
      pageTheme: PageTheme(
+       theme: ThemeData.withFont(base: font),
 // 省略
```

フォントのオブジェクト化には pdf/widgets の [Fontクラス](https://pub.dev/documentation/pdf/latest/widgets/Font-class.html) を使用します。

Font.courier() などのfacotryコンストラクタでフォントは指定できますが、日本語の場合はTTFフォントを埋め込む必要があるため、[Font.ttfコンストラクタ](https://pub.dev/documentation/pdf/latest/widgets/Font/Font.ttf.html)で読み込んだフォントデータを渡します。

内容が日本語なのにフォントの指定がなかったり、OTFフォントを指定したりするとエラーが発生するので注意です。

フォントの指定はPageオブジェクトごとに必要になります。

ちなみに、Googleフォントであればこの後PDFのプレビューで使用する `printingライブラリ` の[PdfGoogleFontsクラス](https://pub.dev/documentation/printing/latest/printing/PdfGoogleFonts-class.html)を使用して指定することも可能です！

フォントのDLを自動で行ってくれ、そのままFontオブジェクトを生成してくれるため、わざわざアセットを立てる必要がない上に**一行で完結する**ので大変楽ですね。

（ただし、アセットから読み込んだ方がスピードは上だと思います。また、比較的新しいGoogleフォントはPdfGoogleFontsにないかもしれません）

```diff dart:services > pdf_creator.dart
import 'package:pdf/pdf.dart';
import 'package:pdf/widgets.dart';
+import 'package:printing/printing.dart';

class PdfCreator {
  static Future<Document> create() async {
    // フォントの読み込みとオブジェクト化
+   final Font font = await PdfGoogleFonts.shipporiMinchoRegular();

    final pdf = Document(author: 'Me');

    // 表紙の作成
    final cover = Page(
      pageTheme: PageTheme(
        theme: ThemeData.withFont(base: font),
 // 省略
```

### Page.buildで本文を作成

ここまで設定したら、あとはbuildプロパティでウィジェット（pdf/widgets）を設定して、ページをDocumentオブジェクトに追加して返すだけです。

:::details Page.buildで本文を作成 コード例
```diff dart:services > pdf_creator.dart
class PdfCreator {
  static Future<Document> create() async {
    final fontData = await rootBundle.load('assets/ShipporiMincho-Regular.ttf');
    final font = Font.ttf(fontData);

    final pdf = Document(author: 'Me');

    // 表紙
    final cover = Page(
      pageTheme: PageTheme(
        theme: ThemeData.withFont(base: font),
        pageFormat: PdfPageFormat.a4,
        orientation: PageOrientation.portrait,
        buildBackground: (context) => Opacity(
          opacity: 0.3,
          child: FlutterLogo(),
        ),
      ),
+     build: (context) => Center(
+       child: Column(
+         mainAxisAlignment: MainAxisAlignment.center,
+         children: [
+           Text(
+             BookData.title,
+             style: Theme.of(context).header0.copyWith(fontSize: 60),
+           ),
+           SizedBox(height: 30),
+           Text(
+             BookData.author,
+             style: Theme.of(context).header3,
+           ),
+         ],
+       ),
+     ),
    );

+   pdf.addPage(cover);
    return pdf;
  }
}
```
:::

`material_ui` と同じクラス名なので、どのようなアウトプットになるか想像がつきやすいですよね。

`Theme.of(context)` はもちろん、`material_ui` の ThemeData ではなく、pdf/widgets の[ThemeData](https://pub.dev/documentation/pdf/latest/widgets/ThemeData-class.html)（テキストのスタイル群）を返します。

テキストデータはダミーです。冒頭のgithubリポジトリのdataフォルダを見ていただければわかると思いますが、青空文庫から「こころ」のデータを拝借しました。

このメソッドで作成したDocumentオブジェクトを save() してPDFとしてデータをDLもしくは作成するとこのような見た目になります。

![こころ 夏目漱石](/images/f169be40f13e-20211125.png)

*こころ 夏目漱石*

### MultiPageオブジェクトの設定

次に小説の本編部分をページオブジェクトにしたいと思います。単一ページに収まらない場合はPageクラスではなく、[MultiPageクラス](https://pub.dev/documentation/pdf/latest/widgets/MultiPage-class.html)を使用します。

:::message
1ページに収まりきらないコンテンツをPageに流すと描画エラーが起こります。
:::

:::details MultiPageオブジェクトの設定 コード例
```diff dart:services > pdf_creator.dart
class PdfCreator {
  static Future<Document> create() async {
 // 省略
+   final content = MultiPage(
      pageTheme: PageTheme(
        theme: ThemeData.withFont(base: font),
        pageFormat: PdfPageFormat.a4,
        orientation: PageOrientation.portrait,
      ),
      header: (context) {
        return Padding(
          padding: const EdgeInsets.only(bottom: 30),
          child: Text(BookData.title),
        );
      },
      footer: (context) {
        return Align(
          alignment: Alignment.centerRight,
          child: Text(BookData.author),
        );
      },
      build: (context) {
        return [
          Header(
            level: 0,
            textStyle: Theme.of(context).header0,
            child: Text(
              BookData.chapter1Title,
              style: Theme.of(context).header3,
            ),
          ),
          Paragraph(
            style: Theme.of(context).paragraphStyle,
            text: BookData.chapter1Body,
          ),
          Header(
            level: 0,
            textStyle: Theme.of(context).header0,
            child: Text(
              BookData.chapter2Title,
              style: Theme.of(context).header3,
            ),
          ),
          Paragraph(
            style: Theme.of(context).paragraphStyle,
            text: BookData.chapter2Body,
          ),
          Header(
            level: 0,
            textStyle: Theme.of(context).header0,
            child: Text(
              BookData.chapter3Title,
              style: Theme.of(context).header3,
            ),
          ),
          Paragraph(
            style: Theme.of(context).paragraphStyle,
            text: BookData.chapter3Body,
          ),
        ];
      },
    );
    
    pdf.addPage(cover);
+   pdf.addPage(content);
    return pdf;
}
```
:::

Pageクラスと異なる点としては、`header`と`footer`というコールバックがある点かと思います。

これらはWordなどでお馴染みのヘッダー、フッターの設定です。`build`と同じく pdf/widgets を使用してウィジェットを作ります。

build内で使用している [Header](https://pub.dev/documentation/pdf/latest/widgets/Header-class.html), [Paragraph](https://pub.dev/documentation/pdf/latest/widgets/Paragraph-class.html) は `material_ui` にはない pdf/widgets 独自のウィジェットです。

`Header` はいわゆる「見出し」、`Paragraph` は「段落」を描画するテキストウィジェットです。それぞれ `styleプロパティ` でPageThemeで設定したThemeDataのテキストスタイルを指定することができます。

また `Header` では `levelプロパティ` で見出しレベルを設定することができます。

ここで設定したMultiPageの見た目はこんな感じになります。

:::details 「こころ」PDFの本文ページ
![「こころ」本文](/images/ad92ceff6e11-20211125.png)

*「こころ」本文*
:::

これでPDFのデータを作成する機能が完成しました。これをファイル化してディレクトリに保存したりDLしたりする機能は別のテーマになるので省略させていただきます。

# PDFデータをプレビューする

PDFのプレビュー表示は同じ作者による [printingライブラリ](https://pub.dev/documentation/printing/latest/) を使用します。

使い方は簡単で、[PdfPreview](https://pub.dev/documentation/printing/latest/printing/PdfPreview-class.html)というウィジェットのbuildメソッドでPDFデータの元となる[Uint8List](https://api.dart.dev/dart-typed_data/Uint8List-class.html)（符号なし8ビット整数の配列）を生成するだけです。後は PdfPreview がデータの表示をしてくれます。

`Uint8List`を生成するには先ほど `PdfCreator.create()` で作成した `Document` の [save()](https://pub.dev/documentation/pdf/latest/widgets/Document/save.html) メソッドを使用します。

:::details PDFデータをプレビューする コード例
```diff dart:views > preview_page.dart
import 'package:material_ui/material_ui.dart';
+import 'package:printing/printing.dart';

import '../services/pdf_creator.dart';
import '../services/save_helper/save_helper.dart';

class PreviewPage extends StatelessWidget {
  final String fileName;

  const PreviewPage(
    this.fileName, {
    super.key,
  });

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(fileName),
      ),
+     body: PdfPreview(
        maxPageWidth: 600,
        allowPrinting: true,
        allowSharing: false,
        canChangeOrientation: false,
        canChangePageFormat: false,
        canDebug: false,
        loadingWidget: const LinearProgressIndicator(),
+       build: (format) async {
+         final pdf = await PdfCreator.create();
+         return await pdf.save();
+       },
        actions: [
          PdfPreviewAction(
            icon: const Icon(Icons.download),
            onPressed: (context, build, format) async {
              await SaveHelper.save(
                bytes: await build(format),
                fileName: fileName,
                platform: Theme.of(context).platform,
              );
            },
          ),
        ],
      ),
    );
  }
}
```
:::

`PdfPreview` にもたくさんのプロパティがあります。一部ごく簡単に説明すると、、

- maxPageWidth: PDF表示部分の横幅
- allowPrinting: 印刷機能を使用するか
- allowSharing: シェア機能を使用するか
- canChangeOrientation: オリエンテーションを変更可能にするか
- canChangePageFormat: ページサイズを変更可能にするか
- loadingWidget: データロード中に表示するウィジェット（指定なしの場合は[これ](https://pub.dev/documentation/material_ui/latest/material_ui/CircularProgressIndicator-class.html)になる）

という感じです。

これでPDFを生成、プレビュー表示、保存（については興味がある方はgithubをご参照ください）する機能をFlutterで作ることができました。

![サンプル動作イメージ](/images/b86a531f0e6e-20211124.gif)

*サンプル動作イメージ*

（参考ソースコード）

https://github.com/toshi-kuji/zenn-articles/tree/main/zenn-create-pdf

# 最後に

本記事は以下のコンテンツを参考にさせていただきました。

ライブラリ公式のgithub（サンプル豊富で勉強になります）

https://github.com/DavBfr/dart_pdf/tree/master/demo/lib/examples

PDFとはなんぞ

https://www.antenna.co.jp/pdf/reference/FontEmbedding.html

ウェブ全盛の時代でもPDFは広く活用されているので、Flutterでもこのようなライブラリが利用できてとてもありがたく感じます。

https://github.com/DavBfr/dart_pdf/tree/master/pdf

https://pub.dev/packages/pdf
