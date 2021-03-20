アプリケーション独自のダイアログを表示するメソッドを提供します。

```C#
public interface IDialog
```

# 基本情報
**名前空間**　　　TRS.TMS12.Interfaces  
**アセンブリ**　　MS-12.PluginHost.dll  

# メソッド
## void Show(string text, string caption, ImageSource icon, bool isButtonEnabled  = true);
汎用的なダイアログを表示します。

### パラメーター
#### `text` string
表示するテキスト。

#### `caption` string
タイトル バーに表示するキャプション。

#### `icon` System.Windows.Media.ImageSource
タイトル バーに表示するアイコン。

#### `isButtonEnabled` bool
「確認」ボタンを有効にするか。

### 備考
原則 
[ShowErrorDialog(string, bool)](IDialogインターフェイス#void-showerrordialogstring-text-bool-isbuttonenabled--true) メソッド、
[ShowWarningDialog(string, bool)](IDialogインターフェイス#void-showwarningdialogstring-text-bool-isbuttonenabled--true) メソッド、
[ShowInformationDialog(string, bool)](IDialogインターフェイス#void-showinformationdialogstring-text-bool-isbuttonenabled--true) メソッド、
[ShowNotImplementedDialog(string, bool)](IDialogインターフェイス#void-shownotimplementeddialogstring-text-bool-iscollectinginformation--false) メソッド、
[ShowConfirmDialogAsync(string)](IDialogインターフェイス#void-showerrordialogstring-text) メソッド
を使用し、これらのメソッドで実現できない場合のみこのメソッドを使用して下さい。

## void Show(string text, string caption, bool isButtonEnabled = true);
汎用的なダイアログを表示します。

### パラメーター
#### `text` string
表示するテキスト。

#### `caption` string
タイトル バーに表示するキャプション。

#### `isButtonEnabled` bool
「確認」ボタンを有効にするか。

### 備考
原則 
[ShowErrorDialog(string, bool)](IDialogインターフェイス#void-showerrordialogstring-text-bool-isbuttonenabled--true) メソッド、
[ShowWarningDialog(string, bool)](IDialogインターフェイス#void-showwarningdialogstring-text-bool-isbuttonenabled--true) メソッド、
[ShowInformationDialog(string, bool)](IDialogインターフェイス#void-showinformationdialogstring-text-bool-isbuttonenabled--true) メソッド、
[ShowNotImplementedDialog(string, bool)](IDialogインターフェイス#void-shownotimplementeddialogstring-text-bool-iscollectinginformation--false) メソッド、
[ShowConfirmDialogAsync(string)](IDialogインターフェイス#void-showerrordialogstring-text) メソッド
を使用し、これらのメソッドで実現できない場合のみこのメソッドを使用して下さい。

## void ShowErrorDialog(string text, bool isButtonEnabled = true);
エラー ダイアログを表示します。

### パラメーター
#### `text` string
表示するテキスト。

#### `isButtonEnabled` bool
「確認」ボタンを有効にするか。

## void ShowWarningDialog(string text, bool isButtonEnabled = true);
警告ダイアログを表示します。

### パラメーター
#### `text` string
表示するテキスト。

#### `isButtonEnabled` bool
「確認」ボタンを有効にするか。

## void ShowInformationDialog(string text, bool isButtonEnabled = true);
情報ダイアログを表示します。

### パラメーター
#### `text` string
表示するテキスト。

#### `isButtonEnabled` bool
「確認」ボタンを有効にするか。

### 例：処理をしている間、ダイアログを表示する
```C#
PluginHost.Dialog.ShowInformationDialog("処理中…", false);
await Task.Delay(1000); // 何らかの重い処理
PluginHost.Dialog.Hide();
```

## void ShowNotImplementedDialog(string text, bool isCollectingInformation = false);
エラー ダイアログを表示します。

### パラメーター
#### `text` string
表示するテキスト。

#### `isCollectingInformation ` bool
この機能について、情報提供を受け付けているかを示す値。  
`true` に設定すると「情報提供お待ちしております。」というメッセージが表示されます。

## Task&lt;bool> ShowConfirmDialogAsync(string text);
中止、確認の 2 つの選択肢をもつダイアログを表示します。このメソッドは待機可能です。

### パラメーター
#### `text` string
表示するテキスト。

### 例
```C#
if (await PluginHost.Dialog.ShowConfirmDialogAsync("アプリケーションを終了してもよろしいですか？"))
{
    Application.Current.Shutdown();
}
```