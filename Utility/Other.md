# その他

## リソースパック

`Assets.zip` に本ソフトで利用されるほぼすべての画像が入っており、このファイルを差し替えることで画像を変更することが可能です。

* サイズは 16x16, 32bit の PNG 画像である必要があります。その他のデータを指定した場合の挙動は未定義です。
* ファイル名・パス名は一言一句同じである必要があります。大文字と小文字は区別されます。
* Unused フォルダ内のファイルは文字通り使用されないため、zipに含める必要はありません。
* 必要なファイルが存在しなかった場合、プログラムが動作を停止する可能性があります。

## ファイル構成


(dll及び基幹設定ファイルは除きます)

* `BattleLog` - 戦闘ログフォルダ
* `ErrorReport` - エラーレポートフォルダ
* `Record` - [レコード](Record)フォルダ
* `Settings` - 設定フォルダ
    * `Configuration.xml` - [設定](Config)ファイル
    * `ShipGroups.xml` - [艦船グループ](ShipGroup)設定ファイル
    * `QuestProgress.xml` - [任務](Quest)進捗記録ファイル
    * `WindowLayout.zip` - ウィンドウ レイアウト設定ファイル
* `Assets.zip` - 画像リソース
* `ElectronicObserver.exe` - 本体
* `EOBrowser.exe` - ブラウザプロセス
* `eolog.log` - 動作ログ




---

*Updated: Version 2.6.2*
