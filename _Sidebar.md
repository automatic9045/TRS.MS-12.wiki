# Users' Wiki
- [インストール方法](インストール方法)

## 設定
### 基本設定
- [アプリケーション設定（App.xml）](アプリケーション設定（App.xml）)
- [端末名設定（Terminal.xml）](端末名設定（Terminal.xml）)
- [メニュー参照先設定（MenuLayoutSources.xml）](メニュー参照先設定（MenuLayoutSources.xml）)

## 要求画面解説
メニュー画面及びその他機能については[マルス端末研究](https://automatic9045.github.io/contents/mars/)（別サイト）も合わせてご参照下さい。

### 整理券
- [整理券](要求画面：整理券)
- [整理券控除](要求画面：整理券控除)

### 入場券
- [入場券](要求画面：入場券)

### その他
- [一括発券](要求画面：一括発券)

## おまけ（別サイト）
- [レシートプリンターで券を印刷する](https://automatic9045.github.io/contents/software/TRS.MS-12/tips/posprinter.html)
- [タッチパネルディスプレイを使用する](https://automatic9045.github.io/contents/software/TRS.MS-12/tips/monitor.html)

# Developers' Wiki
- [各プロジェクトについて](各プロジェクトについて)

## 本体
### インターフェイス
- [IPluginHost](IPluginHostインターフェイス)
- [IDialog](IDialogインターフェイス)

### デリケート
- [ModeEnabledChangedEventHandler](ModeEnabledChangedEventHandlerデリゲート)
- [SendTypeChangedEventHandler](SendTypeChangedEventHandlerデリゲート)

## プラグイン
- [概要](概要)

### インターフェイス
- [IPlugin](IPluginインターフェイス)
- [IPrinterPlugin](IPrinterPluginインターフェイス)
- [ITicketPlugin](ITicketPluginインターフェイス)
- [ITicketPluginExtension](ITicketPluginExtensionインターフェイス)
- [ISender](ISenderインターフェイス)

### クラス
- [TicketBase](TicketBase抽象クラス)（抽象）
- [TicketInfo](TicketInfoクラス)
- [SendResult](SendResultクラス)
- [IssuableSendResult](IssuableSendResultクラス)
- [IssueReservableSendResult](IssueReservableSendResultクラス)
- [KeyTab](KeyTabクラス)

### 列挙型・それに準じるクラス
- [SendTypes](SendTypes列挙型)
- [SendResultType](SendResultType列挙型)
- [Mode](Mode列挙型)
- [PrintWidthes](PrintWidthes静的クラス)（静的クラス）

### その他
- [.pluginlist](.pluginlist)

## サポート
- [FAQ](FAQ)