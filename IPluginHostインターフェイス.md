アプリケーションとプラグインの間でやりとりするためのメソッド、プロパティを提供します。

```C#
public interface IPluginHost
```

# 基本情報
**名前空間**　　　TRS.TMS12.Interfaces  
**アセンブリ**　　MS-12.PluginHost.dll  

# プロパティ
## [IDialog](IDialogインターフェイス) Dialog { get; }
アプリケーション独自のダイアログを表示する為のメソッドを提供する [IDialog](IDialogインターフェイス) を取得します。

## List<[IPlugin](IPluginインターフェイス)> Plugins { get; }
アプリケーションでインスタンスを作成した [IPlugin](IPluginインターフェイス) を取得します。

## [ITicketPlugin](ITicketPluginインターフェイス) CurrentTicket { get; set; }
現在表示している券種を取得・設定します。

## [IPrinterPlugin](IPrinterPluginインターフェイス) CurrentPrinter { get; set; }
現在使用しているプリンターを取得・設定します。

## bool IsOneTimeMode { get; set; }
現在一件操作中であるかを取得・設定します。

## bool IsTestMode { get; set; }
現在営業試験中であるかを取得・設定します。

## [SendTypes](SendTypes列挙型)? SendType { get; set; }
現在の操作種別を取得・設定します。

### 備考
`null` を設定すると、3 連トグルボタンのいずれも押されていない状態になります。

![nullを設定したときのイメージ](https://user-images.githubusercontent.com/67314487/111865756-3c101800-89ac-11eb-9ba6-e38064fafa84.png)

## List<List<[TicketInfo](TicketInfoクラス)>> AllSentTickets { get; }
アプリケーションを起動してからこれまでに発信された全ての [TicketBase](TicketBase抽象クラス) の [TicketInfo](TicketInfoクラス) のリストを取得します。

## List<[IssueReservableSendResult](IssueReservableSendResultクラス)> ReservedTickets { get; }
一括一件操作において予約され、まだ発券されていない [IssueReservableSendResult](IssueReservableSendResultクラス) のリストを取得します。

# イベント
## event [ModeEnabledChangedEventHandler](ModeEnabledChangedEventHandlerデリゲート) ModeEnabledChanged;
各モードの有効・無効が変更されたときに発生します。

### イベントの種類
[ModeEnabledChangedEventHandler](ModeEnabledChangedEventHandlerデリゲート)

## event [SendTypeChangedEventHandler](SendTypeChangedEventHandlerデリゲート) SendTypeChanged;
操作種別が変更されたときに発生します。

### イベントの種類
[SendTypeChangedEventHandler](SendTypeChangedEventHandlerデリゲート)

# メソッド
## void ThrowError(string text, string caption);
データ読込時にエラーを表示します。  
エラーが一つでも発生した場合、パラメーターで設定したメッセージが表示され、ユーザーが実行しているデータの読込は強制的に中止されます。

### パラメーター
#### `text` string
表示するテキスト。

#### `caption` string
エラーの概要を表すキャプション。

### 備考
- 実行中に障害メッセージを表示させるには [IDialog.ShowError(string, bool)](IDialogインターフェイス) メソッドを使用して下さい。

![警告表示のイメージ](https://user-images.githubusercontent.com/67314487/111865821-97daa100-89ac-11eb-8b9d-f9802b9a2ccc.png)  
警告表示のイメージ

## void ThrowWarning(string text, string caption);
データ読込時に警告を表示します。

### パラメーター
#### `text` string
表示するテキスト。

#### `caption` string
警告の概要を表すキャプション。

### 備考
- 実行中に警告を表示させるには [IDialog.ShowWarning(string, bool)](IDialogインターフェイス) メソッドを使用して下さい。

## void ThrowInformation(string text, string caption);
データ読込時に情報を表示します。

### パラメーター
#### `text` string
表示するテキスト。

#### `caption` string
情報の概要を表すキャプション。

### 備考
- 実行中に情報を表示させるには [IDialog.ShowInformation(string, bool)](IDialogインターフェイス) メソッドを使用して下さい。

## [KeyTab](KeyTabクラス) CreateKeyTabFromFile(string path, int keyCount = 60);
キーレイアウトを表現する List<[KeyInfo](KeyInfoクラス)> を XML ファイルから生成します。

### パラメーター
#### `path` string
XML ファイルのパス。

#### `keyCount ` int
ボタンの個数。

### 戻り値
[KeyTab](KeyTabクラス)

キーレイアウトを表現する List<[KeyInfo](KeyInfoクラス)>。

## void GoToSideMenu();
サイドメニューに画面を遷移します。