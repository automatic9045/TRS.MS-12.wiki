券を印刷するプリンターのインターフェイスです。

```C#
public interface IPrinterPlugin : IPlugin
```

# 基本情報
**名前空間**　　　TRS.TMS12.Interfaces  
**アセンブリ**　　MS-12.PluginHost.dll  

# プロパティ
## string PrinterName { get; }
この券種の名称を取得します。

## int PrintWidth { get; }
このプリンターで印刷可能な紙幅 [mm] を取得します。  
このプロパティの設定には、[PrintWidthes](PrintWidthes静的クラス) のメンバー定数を利用すると便利です。

# メソッド
## void Initialize(string printerName);
プリンターを初期化します。

### パラメーター
#### `printerName` string
App.xml で設定されたプリンター名。

## void Dispose();
プリンターを開放します。

## void Print(List<TicketBase> tickets, int issuingNumber, Action<int> onPrint, Action<Exception, int> onError);
券を印刷します。

### パラメーター
#### `tickets` List<[TicketBase](TicketBase抽象クラス)>
印刷対象の [TicketBase](TicketBase抽象クラス) のリスト。

#### `issuingNumber` int
各発行毎に附番されるユニークな番号。

#### `onPrint` Action<int>
[TicketBase](TicketBase抽象クラス) の印刷が完了する毎に呼び出すアクション。  
引数には、印刷が完了した [TicketBase](TicketBase抽象クラス) の tickets パラメーターにおけるインデックスをとります。

#### `onError` Action<Exception, int>
エラー発生時に呼び出すアクション。  
引数には、発生した例外、例外発生時に印刷していた [TicketBase](TicketBase抽象クラス) の tickets パラメーターにおけるインデックスをとります。