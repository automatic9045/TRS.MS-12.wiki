このインターフェイスを実装したクラスはプラグインとして認識されます。  
プラグインアセンブリの配置ディレクトリには制約があります。詳しくは[こちら](プラグイン概要)

```C#
public interface IPlugin
```

# 基本情報
**名前空間**　　　TRS.TMS12.Interfaces  
**アセンブリ**　　MS-12.PluginHost.dll  

# プロパティ
## [IPluginHost](IPluginHostインターフェイス) PluginHost { get; set; }
アプリケーションとプラグインの間でやりとりするためのメソッド、プロパティを提供する [IPluginHost](IPluginHostインターフェイス) を取得します。