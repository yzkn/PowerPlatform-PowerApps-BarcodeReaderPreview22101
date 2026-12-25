# PowerPlatform-PowerApps-BarcodeReaderPreview22101

Power Apps で実装したバーコードリーダーアプリ（Released version 22101）

バーコードリーダーコントロールの動作を確認するためのサンプルです。Released version 22101 で実験段階の機能として追加されたコントロールを、現在のバージョンに更新しています。

| 読み取りの結果 | 読み取る種類の選択 |
| --- | --- |
| ![読み取りの結果の画面](Images/App03.png) | ![読み取る種類を選ぶ画面](Images/App04.png) |

画像の結果は、表示の確認に使用した架空の値です。

---

## 構成

| ファイル、フォルダー | 内容 |
| --- | --- |
| [Solutions/BarcodeReaderPreview_1_1_0_0.zip](Solutions/BarcodeReaderPreview_1_1_0_0.zip) | ソリューション (アンマネージド) |
| [Solutions/src](Solutions/src) | ソリューションを展開したソース |
| [Apps](Apps) | 以前のバージョン (キャンバスアプリのパッケージ) |
| [Images](Images) | 画面の画像。`App03.png` と `App04.png` 以外は以前のバージョンのもの |

ソリューション `BarcodeReaderPreview` に含まれるのは、キャンバスアプリ「BarcodeReaderPreview」だけです。接続とテーブルは使用しません。

## 導入

1. [Solutions/BarcodeReaderPreview_1_1_0_0.zip](Solutions/BarcodeReaderPreview_1_1_0_0.zip) を、Power Apps の [ソリューション] からインポートします。
2. 利用者にアプリを共有します。
3. 読み取りに使用するデバイスの Power Apps でアプリを開きます。

コントロールは、Android、iOS、Windows の Power Apps で動作します。Web ブラウザーでは読み取れません。

以前のバージョンを `Apps` のパッケージから導入している場合、以前のアプリは更新されず、別のアプリとして追加されます。

## 使い方

1. [読み取る種類] で、読み取るバーコードの種類を選びます。複数の種類を選べます。選ばない場合は、自動で判別します。
2. [読み取り方] を選びます。
3. [読み取る] を押し、バーコードを読み取ります。

| 読み取り方 | スキャンモード | 動作 |
| --- | --- | --- |
| 続けて複数 | `ScanMultiple` | 1 回の操作で複数のバーコードを読み取る |
| 選んで 1 件 | `SelectToScan` | カメラに映ったバーコードから 1 件を選ぶ |
| 自動で 1 件 | `AutomaticallyScan` | 最初に検出したバーコードを読み取る |

Windows では、選択に関係なく [自動で 1 件] の動作になります。読み取れる種類もデバイスによって異なります。詳細は [バーコードリーダーコントロール](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/controls/control-barcodereader) を参照してください。

読み取った値は、種類、時刻とともに新しい順に表示されます。

- [コピー] を押すと、その行の値をコピーします。
- [すべてコピー] を押すと、時刻、種類、値をタブ区切りで、古い順にコピーします。Excel などに貼り付けられます。
- [消去] を押すと、結果をすべて消去します。次に読み取るまでは、[元に戻す] で戻せます。

結果は保存されません。アプリを閉じると消えます。

## 使用している式

複数の種類を指定する場合は、種類の値をつなげて `BarcodeType` に設定します。

```powerfx
'BarcodeReader.BarcodeType'.QRCode & 'BarcodeReader.BarcodeType'.Ean
```

`OnScan` では、読み取った値の表 `Barcodes` を、時刻を付けてコレクションに追加します。

```powerfx
Set(gAt, Now());
Collect(Scans, ForAll(BarcodeReader1.Barcodes As b, {At: gAt, Type: b.Type, Value: b.Value}))
```

## Released version 22101 のコントロールとの違い

以前のアプリに含まれるコントロール (1.0.9) と、このバージョンのコントロール (1.0.25) の定義を比較した結果です。

| 項目 | 1.0.9 | 1.0.25 |
| --- | --- | --- |
| 段階 | 実験段階。[設定] の [近日公開の機能] で有効にする ([画像](Images/Setting01.png)) | 正式版。廃止された「バーコードスキャナー」の後継 |
| `ScanningMode` | なし | `AutomaticallyScan`、`SelectToScan` (既定値)、`ScanMultiple`、`ScanInline` |
| `ScanningQuality` | なし | `Automatic` (既定値)、`Low`、`Medium`、`High`、`VeryHigh` |
| `BeepOnScan`、`VibrateOnScan` | なし | あり。既定値は `true` |
| `BarcodeType` | `Auto` と 13 種類 | `MicroQRCode` を追加 |

このアプリでは `ScanInline` を使用していません。以前のアプリも、現在の Power Apps Studio で開くと新しいコントロールに更新されます。

Released version 22101 のリリースノート:

- [Released version 22101](https://learn.microsoft.com/en-us/power-platform/released-versions/powerapps-studio-players/3.22101)

引用:

```
New features
    Added an experimental barcode reader with better support for some barcode types.
```

## 以前のバージョンからの変更点

- バーコードリーダーコントロールを 1.0.9 から 1.0.25 に更新しました。
- 最初の 1 件だけを表示していた結果を、種類、値、時刻の一覧に変更しました。
- 結果のコピーと消去を追加しました。
- 読み取る種類と、読み取り方を選べるようにしました。
- 配布の形式を、キャンバスアプリのパッケージからソリューションに変更しました。

---

Copyright (c) 2022 YA-androidapp(https://github.com/YA-androidapp) All rights reserved.
