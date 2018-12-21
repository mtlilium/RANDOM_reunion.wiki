# システム
システムのためのページです
***
## 内容
* [開発環境](#env)
* [データ入出力](#IO)
* [コード規則](#Links)
***
## <a id="env">開発環境</a>
Unity 2018.2.20  
Visual Studio 2017  
.NET Framework 4.x系(C#6)  
***
## <a id="IO">データ入出力</a>
データ形式は通常.jsonで行い、入出力には.NET FrameworkのSystem.Runtime.Serialization.Jsonを用いて(実際はその中のDataContractJsonSerializerクラス)シリアライズ、デシリアライズを行います。Unity提供のシリアライザは通常使いません。どうしても使わなければならないような状況になったときはチーフに連絡してください。  
  
リファレンス  
[System.Runtime.Serialization.Json 名前空間](https://docs.microsoft.com/ja-jp/dotnet/api/system.runtime.serialization.json?view=netframework-4.7.2)  
[DataContractJsonSerializer クラス](https://docs.microsoft.com/ja-jp/dotnet/api/system.runtime.serialization.json.datacontractjsonserializer?view=netframework-4.7.2)
***
## <a id="codingrule">コード規則</a>
基本的には[https://qiita.com/Ted-HM/items/67eddbe36b88bf2d441d](このサイト)を参考とします。  
また、コードに説明をコメントアウトで書いておいてほしいですが、そのほかにもクラスなどの軽い説明を&lt;summary&gt;タグで囲んで書いてほしいです(マウスオーバーでタグの内容が見えます)。  
***
