# システム
システムのためのページです
***
## 内容
* [開発環境](#Env)
* [Git関連](#Git)
* [データ入出力](#IO)
* [コード規則](#Codingrule)
* [ディレクトリ構成](#Dir)
* [クラスなど](#Classes)
    * [システム関係](#Classes_System)
        * [インターフェース](#Interfaces)
        * [SystemScript](#SystemScript)
        * [SystemVariables](#SystemVariables)
        * [JsonIO](#JsonIO)
    * [マップ関係](#Classes_Map)
        * [Field2D&lt;T&gt;](#Field2D&lt;T&gt;)
        * [MapCoordinate](#MapCoordinate)
        * [MapControllScript](#MapControllScript)
        * [MapBuildingScript](#MapBuildingScript)
        * [MapChipScript](#MapChipScript)
***
<details><summary><a id="Env">開発環境</a></summary><div>  

Unity 2018.2.20  
Visual Studio 2017  
.NET Framework 4.x系(C#6)  
</div></details>

***
<details><summary><a id="Git">Git関連</a></summary><div>  

ブランチ名は、タスクを受けた日付_名前_タスク内容　とする。  
単語はスネークケース(アンダースコアで分離)で区切る  
例1　12/26に松田がSampleというクラスを作成するタスクを受けた  
　 　ブランチ名　1226_Matsuda_Sample  
例2　2/7に松田がSampleクラスの関数ABC()を修正するタスクを受けた  
　 　ブランチ名　0207_Matsuda_Sample_Modify_ABC  
</div></details>

***
<details><summary><a id="IO">データ入出力</a></summary><div>  

データ形式は通常.jsonで行い、入出力には.NET FrameworkのSystem.Runtime.Serialization.Jsonを用いて(実際はその中のDataContractJsonSerializerクラス)シリアライズ、デシリアライズを行います。Unity提供のシリアライザは通常使いません。どうしても使わなければならないような状況になったときはチーフに連絡してください。  
  
リファレンス  
[System.Runtime.Serialization.Json 名前空間](https://docs.microsoft.com/ja-jp/dotnet/api/system.runtime.serialization.json?view=netframework-4.7.2)  
[DataContractJsonSerializer クラス](https://docs.microsoft.com/ja-jp/dotnet/api/system.runtime.serialization.json.datacontractjsonserializer?view=netframework-4.7.2)
</div></details>

***
<details><summary><a id="Codingrule">コード規則</a></summary><div>  

基本的には[https://qiita.com/Ted-HM/items/67eddbe36b88bf2d441d](このサイト)を参考とします。  
上記サイトにない追加の規則は以下の通りとします。
* データ入出力などでIDisposableインターフェースを持つもの(入出力でSerializerを利用するときなど)はusingスコープを使う  
* 引数は可能であればpathでディレクトリ、nameで名前を表す。またこのとき、  
    * pathの最後には\は付けない  
    * nameの最後に拡張子は付けない  
    * @を用いた書き方にする  
例  
　C:  
　└DirA  
　　└DirB  
　　　└DirC  
　カレントディレクトリがC:でDirCにFILE.jsonを保存したいとすると  
　path = @"DirA/DirB/DirC"  
　name = FILE  
* コードに説明をコメントアウトで書く
* 上記の他クラスの目的などの軽い説明を&lt;summary&gt;タグで囲んで書く(マウスオーバーでタグの内容が見えます)  
</div></details>

***
<details><summary><a id="Dir">ディレクトリ構成</a></summary><div>  

ディレクトリ・ファイルの構成は以下の通りです。なおまだ具体的なマップ名や建物名が決まっていないため仮の名称です。  
 * ルートディレクトリ (=Application.dataPath)  
    * Temporary マップ移動時などのマップの一時的な保存  
        * Map1 マップ名[Map1]のデータの一時的な保存ディレクトリ  
            * Map1.json マップ名[Map1]のデータの一時的な保存ファイル  
            * ...  
        * Map2 マップ名[Map2]のデータの一時的な保存ディレクトリ  
        * ...  
     * Save セーブ用ディレクトリ  
        * Save1 セーブ名[Save1]のディレクトリ  
            * Map1 マップ名[Map1]のデータの保存ディレクトリ 
                * Map1.json マップ名[Map1]のデータの保存ファイル  
            * Map2 マップ名[Map2]のデータの保存ディレクトリ  
            * ...  
        * Save2 セーブ名[Save2]のディレクトリ  
        * ...  
    * Data データディレクトリ  
        * Building 建物やマップのデータディレクトリ  
            * Map1 Map1の建物やマップのデータディレクトリ  
                * Surface マップ地表のデータディレクトリ  
                    * Default.json デフォルトのマップ地表データ  
                    * Summer.json 夏用のマップ地表データ(例)  
                    * ...  
                * House1 家1のデータディレクトリ  
                    * Default.json デフォルトデータ  
                    * Underconstruction.json 建築中のデータ(例)  
                    * ...  
                * House2 家2のデータディレクトリ  
                    * Default.json デフォルトデータ  
                    * ...  
                * ...  
            * Map2 Map2の建物やマップのデータディレクトリ  
            * ...  
  
Default.jsonはその構造(マップの建物やマップ地表)の一番初めにロードするデータです。
</div></details>

***
