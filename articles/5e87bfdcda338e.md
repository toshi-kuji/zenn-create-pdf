---
title: "ピュアDart / Flutter で Excel ファイルを生成・保存する"
emoji: "🦖"
type: "tech"
topics: ["flutter", "dart"]
published: true
# original_url: https://zenn.dev/inari_sushio/articles/5e87bfdcda338e
# published_at: 2021-10-24T23:04:15.593+09:00
# updated_at: 2021-10-24T23:33:01.583+09:00
# liked_count_snapshot: 8
# wayback_url: https://web.archive.org/web/20260116122717id_/https://zenn.dev/inari_sushio/articles/5e87bfdcda338e
---

![エクセルの写真](../images/0d588097b00ecbbfb43c98e1.jpg)

*photo from [Unsplash/@impelling](https://unsplash.com/@impelling)*

:::message
**2026年12月（Flutter 3.50 / Dart 3.14 時点）更新**

- `excel` **4.x**（最新 `4.0.6`）では大きな破壊的変更があり、セル値は生文字列ではなく `sealed class CellValue`（`TextCellValue` / `IntCellValue` / `DoubleCellValue` など）になり、色指定も `String` ではなく `ExcelColor`（`ExcelColor.red` 等）を使用します。
- `path_provider` は `^2.1.7`、UI 側は `package:material_ui/material_ui.dart` / `super.key` に更新しています。
- なお、より高速・多機能なメンテナンス継続フォークとして [`excel_plus`](https://pub.dev/packages/excel_plus) や [`excel_community`](https://pub.dev/packages/excel_community) も登場しています。
:::

[excelライブラリ](https://pub.dev/packages/excel)と[path_providerライブラリ](https://pub.dev/packages/path_provider)を使用してエクセルファイルを生成、保存する方法です。

![](../images/19067fb43dd13058827fb3a3.gif)

*エクセルファイルの生成*

（使用バージョン）

- `excel`: ^4.0.6
- `path_provider`: ^2.1.7

# ピュアDart （Macのみ検証）

```dart
import 'dart:io';

import 'package:excel/excel.dart';

void main() {
  // OSのユーザー名を入れる
  const user = 'user';
  const fileName = 'test';
  // Macの場合
  const path = '/Users/$user/Desktop/$fileName.xlsx';

  // 1.
  final excel = Excel.createExcel();
  final sheet1 = excel['Sheet1'];
  final cell = sheet1.cell(
    CellIndex.indexByColumnRow(columnIndex: 0, rowIndex: 0),
  );
  cell.value = TextCellValue('アイウエオ');

  // 2.
  final List<int>? bytes = excel.encode();
  if (bytes != null) {
    File(path)
      ..createSync(recursive: true)
      ..writeAsBytesSync(bytes);
  }
}
```

### 1. エクセルオブジェクトの生成とセルデータの設定

**`Excel.createExcel()`** で `Excel` オブジェクトを生成します。

`Excel` オブジェクトは **`[]` オペレーター** が定義されており、シート名の文字列を指定することで `Sheet` オブジェクトを取得できます。

`Sheet` オブジェクトの **`cell` メソッド** は `Data` オブジェクトを返します。

`Data` オブジェクトはセルの値（`excel` 4.x では `CellValue` のサブクラス：`TextCellValue` / `IntCellValue` / `DoubleCellValue` / `BoolCellValue` / `DateCellValue` / `DateTimeCellValue` / `TimeCellValue` / `FormulaCellValue`）、スタイル、番地などをプロパティとして持ちます。

### 2. エクセルオブジェクトのデータ化とファイル生成

**`excel.encode()`** で `Excel` オブジェクトを `dart:io` の `File` に書き込める形式（バイト配列）に変換します。

**`File().createSync()`** でファイル生成、

**`File().writeAsBytesSync()`** でファイルにデータを書き込みます。

`createSync` の `recursive` が `true` の場合はディレクトリが存在しない場合に生成します。

# Flutter （Web, iOS, macOS, Androidのエミュレーターで検証）

```dart
import 'dart:io';

import 'package:excel/excel.dart';
import 'package:flutter/foundation.dart';
import 'package:material_ui/material_ui.dart';
import 'package:path_provider/path_provider.dart';

class MyHomePage extends StatelessWidget {
  const MyHomePage({super.key});

  Future<void> _create() async {
    final excel = Excel.createExcel();
    final sheet1 = excel['Sheet1'];
    final cellStyle = CellStyle(
      bold: true,
      underline: Underline.Double,
      fontSize: 100,
      fontColorHex: ExcelColor.red,
      backgroundColorHex: ExcelColor.yellow,
    );

    final cell = sheet1.cell(CellIndex.indexByString('A1'));
    cell.cellStyle = cellStyle;
    cell.value = TextCellValue('あいうえお');

    const fileName = 'test.xlsx';
    // 1. Flutter Web
    final List<int>? fileBytes = excel.save(fileName: fileName);

    // Web対応だけなら以降必要なし
    if (!kIsWeb && fileBytes != null) {
      late final String? path;
      if (defaultTargetPlatform == TargetPlatform.android) {
        // 2. Android
        path = '/storage/emulated/0/Download';
      } else if (defaultTargetPlatform == TargetPlatform.iOS) {
        // 3. iOS
        path = (await getApplicationDocumentsDirectory()).path;
      } else if (defaultTargetPlatform == TargetPlatform.macOS) {
        // 4. macOS
        path = (await getDownloadsDirectory())?.path;
      } else {
        path = null;
      }
      if (path != null) {
        File('$path/$fileName')
          ..createSync(recursive: true)
          ..writeAsBytesSync(fileBytes);
      }
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: ElevatedButton(
          onPressed: _create,
          child: const Text('create'),
        ),
      ),
    );
  }
}
```

### 1. Webの場合

**`excel.save(fileName: fileName)`** を実行することで生成したデータをダウンロードします。Webだけに対応させる場合は以降の処理は必要ないです。

Web以外でも対応させる場合は、ファイル保存の処理に使うために `save` メソッドが返すバイト配列を変数に保存しておきます。

### 2. Androidの場合

ここでは `path_provider` を使わずに、ファイルアプリの **「ダウンロード」フォルダ** へのパスを直接指定しています（実運用や Android 11+ の Scoped Storage 制約を考慮する場合は `MediaStore` や共有シート（`share_plus` 等）、ファイル保存ダイアログの利用も検討してください）。

`path_provider` の `getExternalStorageDirectory()` を使っても良かったのですが、階層が深くなってユーザー目線的に不便かなと思いこのようにしています。

### 3. iOSの場合

`path_provider` の **`getApplicationDocumentsDirectory()`** を使用。「ファイル」アプリからこのドキュメントフォルダへアクセスするには `Info.plist` で次のように指定する必要があります（[参考](https://developer.apple.com/documentation/bundleresources/information_property_list/uisupportsdocumentbrowser)）。

```xml:ios/Runner/Info.plist
<plist version="1.0">
<dict>
  <!-- （省略） -->
  <key>UISupportsDocumentBrowser</key>
  <true/>
</dict>
</plist>
```

![](../images/8d64a003036749108a353f41.png)

*ファイルアプリ*

### 4. macOSの場合

`path_provider` の **`getDownloadsDirectory()`** を使用。entitlements ファイルを次のように指定して、書き込み許可を与える必要があります（[参考](https://developer.apple.com/documentation/bundleresources/entitlements/com_apple_security_files_downloads_read-write)）。

```xml:macos/Runner/*.entitlements
<plist version="1.0">
<dict>
  <!-- （省略） -->
  <key>com.apple.security.files.downloads.read-write</key>
  <true/>
</dict>
</plist>
```

Flutter で作成する macOS アプリはデフォルトでサンドボックス化されているため、アプリ自身が読み書きできるフォルダは制限されています。

（参考）

https://docs.flutter.dev/platform-integration/macos/building

https://developer.apple.com/documentation/security/app_sandbox

# 最後に

Flutterにおけるエクセルファイル関連のライブラリはこちらも人気です。

https://pub.dev/packages/syncfusion_flutter_xlsio

excelライブラリより高機能みたいなのですが、ピュアDartでは使えないみたいなので今回は使用しませんでした。

syncfusion_flutter_xlsio を使うにはSyncfusion社のコミュニティライセンスが必要みたいです（一定規模の開発でのライセンス取得は無料）が、ライブラリの使用にあたりライセンスキーの入力などは[必要ありません](https://www.syncfusion.com/forums/162585/where-to-place-licence-key-in-flutter-project)。
